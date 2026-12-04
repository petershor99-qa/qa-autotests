# Бонус — Тестируем фоновые задачи (планировщик) 🕰

🎯 **Цель модуля:** разобрать паттерн, который не попал в основной курс, потому что раньше в проекте не было для него подходящего примера — тестирование кода, который сам открывает сессию БД, а не получает её параметром.

Это дополнительный модуль после основной части курса на реальном примере из более позднего апдейта бота («Босс-файт за 1-е место»).

---

## 1. Напоминание: как тестировался хендлер (Модуль 7)

В `test_handlers.py` мы всегда передавали `db` — фикстуру с сессией — прямо в функцию:

```python
async def do_cancel_match(callback, session: AsyncSession, bot: Bot): ...

await do_cancel_match(cb1, db, bot)   # db — наша тестовая сессия
```

Это работает, потому что `session` — **параметр функции**. В проде его туда подставляет `DatabaseMiddleware` на каждый апдейт, в тесте — подставляем мы сами. Функция вообще не знает и не должна знать, откуда взялась сессия — ей всё равно дали готовую.

---

## 2. Другая история: `bot/scheduler.py`

Открой любую функцию в `bot/scheduler.py`, например `check_champion_auto_release`:

```python
async def check_champion_auto_release(bot: Bot) -> None:
    async with async_session() as session:
        champion = await get_champion(session)
        ...
```

Заметил разницу? У функции только один параметр — `bot`. Сессии `session` в аргументах нет вообще. Функция **сама** внутри себя открывает сессию через `async_session()` — это функция-фабрика, импортированная из `bot/db/database.py`, которая создаёт сессию к **настоящей** продовой базе.

Это осмысленно: планировщик (`APScheduler`) вызывает эти функции сам, по расписанию, а не в ответ на апдейт от Telegram — никакого middleware, которое подставило бы сессию, тут нет и не может быть. Поэтому функция берёт её сама.

```mermaid
flowchart TB
  subgraph Хендлер
    H["do_cancel_match(callback, session, bot)"] --> HS["session передана параметром"]
  end
  subgraph Планировщик
    S["check_champion_auto_release(bot)"] --> SS["session = async_session() — внутри функции"]
  end
```

---

## 3. Почему старый трюк тут не сработает

В тестах хендлеров мы просто подставляли `db` вместо `session` — потому что это был параметр. А как подставить тестовую сессию сюда, если функция сама решает, откуда её взять, и параметра для этого нет?

🛠 Если бы ты просто вызвал `await check_champion_auto_release(bot)` в тесте — функция бы честно попыталась открыть сессию к **настоящей** боевой базе (или упала бы, потому что её и не существует на тестовой машине). Это не то, что нам нужно.

---

## 4. Решение: подменить саму фабрику `async_session`

Раз функция берёт `async_session` из модуля `bot.scheduler` (она туда импортирована сверху файла: `from bot.db.database import DATABASE_URL, async_session`), можно **временно подменить именно эту импортированную ссылку** на свою — указывающую на тестовую in-memory базу. В этом помогает `monkeypatch` — специальная фикстура pytest, которая после теста сама всё возвращает как было.

```python
async def test_champion_auto_release_transfers_after_7_days_inactive(monkeypatch):
    import bot.scheduler as sched

    # 1. Своя тестовая база — как в Модуле 6, но фабрику (factory) не прячем в фикстуру,
    #    а держим отдельно, потому что она нужна нам ЕЩЁ РАЗ — ниже, для проверки.
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    factory = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

    # 2. Подменяем async_session ИМЕННО В bot.scheduler — не в bot.db.database!
    monkeypatch.setattr(sched, "async_session", factory)

    # 3. Готовим данные — обычным образом, через свою же factory
    async with factory() as s:
        champion = _player(1, "Champion", rating=1200.0)
        champion.is_champion = True
        ...
        await s.commit()

    # 4. Вызываем реальную функцию планировщика — как есть, без изменений
    bot = AsyncMock()
    await sched.check_champion_auto_release(bot)

    # 5. Проверяем результат — через ту же factory, свежим select
    async with factory() as s:
        r = await s.execute(select(Player).where(Player.id == 1))
        champion_after = r.scalar_one()

    assert champion_after.is_champion is False
```

> 📌 **Обновление:** шаги 1 и часть кода выше (создание `engine`/`factory` руками внутри теста) показывают, как это писалось на момент этого модуля. Позже ровно этот кусок — повторявшийся ещё в дюжине похожих тестов — вынесли в отдельную фикстуру `db_factory` (в `tests/conftest.py`), и тест стал начинаться просто с `async def test_...(monkeypatch, db_factory):`, без шага 1 вообще. Сама идея с `monkeypatch.setattr(sched, ...)` (шаг 2) не изменилась ни капли — подробности переноса в Модуле 12.

---

## 5. Тонкость, которая ловит новичков: `sched.async_session`, а не `database.async_session`

Самая частая ошибка с `monkeypatch` — подменить не то место. `async_session` физически определена в `bot/db/database.py`, и первое желание — подменить её там:

```python
# ТАК НЕ СРАБОТАЕТ:
import bot.db.database as database
monkeypatch.setattr(database, "async_session", factory)
```

Но `bot/scheduler.py` в момент импорта сделал `from bot.db.database import async_session` — это скопировало ссылку на функцию **в своё собственное пространство имён**, `bot.scheduler.async_session`. После этого `bot.scheduler.async_session` и `bot.db.database.async_session` — это уже два разных «ярлыка» в Python, хоть изначально они и указывали на одно и то же. Подмена одного не трогает другой.

```mermaid
flowchart LR
  DB["bot.db.database.async_session"] -->|"импортирована в"| SCHED["bot.scheduler.async_session"]
  SCHED -->|"использует внутри себя"| FN["check_champion_auto_release()"]
  Patch["monkeypatch.setattr(sched, ...)"] -.подменяет именно эту ссылку.-> SCHED
```

**Правило:** `monkeypatch.setattr` нужно применять к тому модулю, **который реально вызывает** подменяемое имя — не туда, где оно изначально объявлено.

---

## 🛠 Попробуй сам

1. Открой `tests/test_boss_fight.py`, найди все три теста на `check_champion_auto_release` (успешная передача трона / нет кандидатов / рано ещё). Сравни, чем отличаются входные данные — что именно в каждом тесте не даёт функции сработать «слишком рано» или «без причины».
2. Найди в `tests/test_handlers.py` более ранние примеры того же паттерна — тесты `test_daily_summary_new_sections` и `test_weekly_digest_standings_and_heroes`. Они используют `monkeypatch.setattr(sched, "async_session", factory)` для функций итогов дня/недели — тот же приём, просто написан раньше, чем ты про него узнал.
3. Ответь себе: если бы `send_match_reminders` (тоже в `bot/scheduler.py`) вдруг стала принимать `session` параметром, как хендлеры — тест на неё стал бы проще или сложнее? Что бы пришлось поменять в самом `main.py`/`bot/scheduler.py`, чтобы это заработало?

---

## 🎯 Итог модуля

| | Хендлер (Модуль 7) | Джоба планировщика (этот модуль) |
|---|---|---|
| Откуда сессия | параметр функции, подставляет middleware | функция сама открывает через `async_session()` |
| Как подменить в тесте | передать `db` вместо параметра | `monkeypatch.setattr(sched, "async_session", factory)` |
| Частая ошибка | — | подменить не в том модуле (`database`, а не `scheduler`) |
| Что общее | и там, и там — реальная FSM/БД, замокан только Telegram (`bot`) | то же самое |

Смысл один и тот же, что и весь курс: **не мокай то, что можно оставить настоящим** (in-memory база — не мок, а честная лёгкая версия настоящей). Разница только в том, *куда именно* приходится «подсунуть» тестовую версию, когда код не принимает зависимость параметром, а достаёт её сам.
