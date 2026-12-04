# Модуль 6 — pytest глубже: параметризация, фикстуры, моки 🧰

🎯 **Цель модуля:** три инструмента, без которых тесты на реальном проекте превращаются в копипасту — `@pytest.mark.parametrize`, фикстуры (`fixture`) и моки (`Mock`/`AsyncMock`).

---

## 1. Проблема, которую решает параметризация

В Модуле 5 ты дописывал тесты вида:

```python
def test_deuce_14_12_is_valid():
    assert validate_set_score(14, 12) is None

def test_deuce_gap_three_is_invalid():
    assert validate_set_score(14, 11) == "invalid"

def test_zero_eleven_opponent_wins():
    assert validate_set_score(0, 11) is None
```

Заметь: три функции, но внутри — одна и та же мысль: «дай на вход счёт, сверь с ожиданием». Меняются только числа. Копировать такой блок 10 раз — плохая идея: если завтра поменяется сигнатура функции, придётся чинить 10 мест.

---

## 2. `@pytest.mark.parametrize` — один тест, много кейсов

Вот **настоящий пример** из `tests/test_handlers.py` (я писал его для тестов на невалидный ввод счёта):

```python
@pytest.mark.parametrize("text", ["10:9", "11:10", "-1:5", "5:-1", "abc:def", "11:"])
async def test_process_set_score_rejects_invalid_inputs(db, text):
    """Нарушение правил настольного тенниса или мусор вместо цифр — партия не
    добавляется, пользователь получает объяснение."""
    st = await _prep_input_state(1)
    msg = _message(1, text)
    await process_set_score(msg, st)
    data = await st.get_data()
    assert data["sets_data"] == []
    msg.answer.assert_called()
```

Как это читать:

| Кусок | Значит |
|---|---|
| `@pytest.mark.parametrize("text", [...])` | «прогони этот тест 6 раз, каждый раз подставляя в параметр `text` следующее значение из списка» |
| `async def test_...(db, text)` | `text` — не выдумка, это и есть тот самый параметр из строки выше |
| pytest сам создаст | `test_process_set_score_rejects_invalid_inputs[10:9]`, `[11:10]`, `[-1:5]` и т.д. — 6 отдельных тестов в выводе |

```mermaid
flowchart LR
  A["@parametrize('text', ['10:9', '11:10', ...])"] --> B["1 функция теста"]
  B --> C1["запуск с text='10:9'"]
  B --> C2["запуск с text='11:10'"]
  B --> C3["запуск с text='abc:def'"]
  B --> C4["... и так для каждого значения"]
```

Один блок кода → шесть проверок в отчёте pytest. Упадёт один кейс — увидишь ровно какой, остальные пять останутся зелёными.

> 💡 Правило: если ты пишешь два теста подряд, у которых тело **одинаковое**, а отличаются только входные данные и ожидание — это кандидат на `parametrize`.

---

## 3. Фикстуры — «подготовка», которая не повторяется в каждом тесте

> 📌 **Обновление:** ниже фикстура `db()` показана там, где она физически жила на момент написания этого модуля — в начале `test_handlers.py`. Позже её (и ещё несколько похожих копий из других файлов) перенесли в отдельный `tests/conftest.py` — то, ЧТО такое фикстура и как она работает, не изменилось ни на йоту, изменилось только то, в каком файле её теперь искать. Подробности и почему так — в Модуле 12.

Открой `tests/test_handlers.py`, самое начало (на момент написания этого раздела):

```python
@pytest_asyncio.fixture
async def db():
    engine = create_async_engine("sqlite+aiosqlite:///:memory:")
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    factory = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
    async with factory() as s:
        yield s
    await engine.dispose()
```

Перевод на человеческий:
> «Перед каждым тестом, которому это нужно, — создай пустую базу данных в памяти, дай тесту сессию для работы (`s`), а после теста — убери за собой (`dispose`)».

А вот как тест этим пользуется:

```python
async def test_send_challenge_creates_active_match(db):
    p1, p2 = _player(1, "Alice"), _player(2, "Bob")
    db.add_all([p1, p2])
    await db.flush()
    ...
```

Смотри внимательно: `db` — это **параметр функции теста**, а не импорт. pytest видит имя `db` в аргументах, ищет фикстуру с таким же именем и **сам** её вызывает и подставляет результат.

```mermaid
flowchart TB
  A["pytest видит: def test_xxx(db)"] --> B["ищет fixture с именем db"]
  B --> C["выполняет fixture: создаёт БД в памяти"]
  C --> D["подставляет готовую сессию в тест как аргумент db"]
  D --> E["тест работает с чистой БД"]
  E --> F["после теста: fixture убирает за собой (dispose)"]
```

**Зачем это нужно.** Без фикстуры каждый тест начинался бы с 6 строк создания движка БД — сотня тестов = сотня копий одного и того же. С фикстурой — одна подготовка, переиспользуется везде, где нужен параметр `db`.

> 💡 В проекте есть и другие хелперы для мелких объектов — например `_player(tid, name)`. Это не pytest-фикстура (нет декоратора `@pytest_asyncio.fixture`), а обычная функция — тоже валидный способ не копипастить подготовку данных, просто без магии pytest. Сейчас (после Модуля 12) она тоже живёт в `conftest.py`, но импортируется явно (`from tests.conftest import _player`) — потому что pytest автоподставляет по имени только настоящие фикстуры, а обычную функцию нужно импортировать самому.

---

## 4. Моки — «подставная деталь» вместо настоящего Telegram

Наш бот шлёт реальные сообщения в Telegram через `Bot.send_message(...)`. В тесте мы **не хотим** реально стучаться в Telegram API — это медленно, требует интернета и токен, и тест не должен зависеть от внешнего сервиса. Вместо настоящего `Bot` подсовываем **подставной объект** — мок.

```python
from unittest.mock import AsyncMock

def _callback(user_id: int, data: str) -> AsyncMock:
    cb = AsyncMock()
    cb.from_user = SimpleNamespace(id=user_id)
    cb.data = data
    cb.message = AsyncMock()
    cb.message.chat = SimpleNamespace(id=user_id)
    cb.message.message_id = 555
    cb.message.edit_text = AsyncMock()
    cb.answer = AsyncMock()
    return cb
```

`AsyncMock()` — это объект, который **притворяется** чем угодно: у него можно вызвать любой метод (`cb.answer()`, `cb.message.edit_text(...)`) — он не упадёт с ошибкой «метода нет», просто запомнит, что его вызвали, и с какими аргументами.

Вот пример из моих же тестов (Задача 4, гонки и границы) — проверяю, что при повторной отмене матча уведомление **не** отправляется второй раз:

```python
async def test_double_cancel_second_call_gets_clean_response(db):
    bot = AsyncMock()
    cb1 = _callback(1, f"cancel_yes_{m.id}")
    await do_cancel_match(cb1, db, bot)
    first_notify_calls = bot.send_message.call_count

    cb2 = _callback(2, f"cancel_yes_{m.id}")
    await do_cancel_match(cb2, db, bot)

    assert bot.send_message.call_count == first_notify_calls  # не задублировано
```

Ключевая идея: `bot` тут — подставной. Мы не проверяем «дошло ли сообщение до живого Telegram» (это вообще не задача автотеста), мы проверяем **поведение нашего кода**: сколько раз он *попытался* позвать `bot.send_message`.

| Что умеет мок | Как используем |
|---|---|
| `mock.method_name.assert_called()` | «метод точно был вызван хоть раз» |
| `mock.method_name.assert_called_once()` | «вызван ровно один раз» |
| `mock.method_name.assert_not_called()` | «вообще не вызывался» |
| `mock.method_name.call_count` | «сколько раз вызывался» — число |
| `mock.method_name.call_args` | «с какими аргументами вызывали последний раз» |

---

## 5. Зачем `Async`Mock, а не просто `Mock`

Бот написан на `aiogram` — всё асинхронное (`async def`, `await`). Если подставить обычный `Mock()` туда, где код делает `await bot.send_message(...)`, Python упадёт с ошибкой: обычный мок не умеет быть `await`-нутым.

`AsyncMock()` — специальная версия мока, которая **можно** ставить туда, где ожидается `await`. Правило простое:

> Код вызывается через `await`? → нужен `AsyncMock`.
> Код вызывается без `await` (обычная функция/объект)? → хватит `Mock` или `SimpleNamespace`.

Именно поэтому в хелперах видишь смесь: `SimpleNamespace` для простых данных (`cb.from_user = SimpleNamespace(id=user_id)` — это просто объект с полем `.id`, ничего асинхронного), и `AsyncMock` там, где реально идёт `await`.

---

## 🛠 Попробуй сам

1. Открой `tests/test_handlers.py`, найди `test_process_set_score_rejects_invalid_inputs` (та самая параметризация из раздела 2). Допиши в список `[...]` ещё один невалидный кейс — например `"20:5"` — и прогони:
   ```
   py -3.13 -m pytest tests/test_handlers.py -k rejects_invalid -v
   ```
   Увидишь новый под-тест `[20:5]` в выводе.
2. Найди в том же файле функцию `_callback(...)`. Найди любой тест, который её использует, и вслух проговори: какие поля мокаются и почему именно эти (подсказка: те поля, которые реально трогает код хендлера).
3. Найди хотя бы один `AsyncMock()` в тестах и хотя бы один `SimpleNamespace(...)`. Объясни себе, почему в этом месте выбрали именно такой вариант.

---

## 🎯 Итог модуля

| Инструмент | Решает проблему | Как узнать |
|---|---|---|
| `@pytest.mark.parametrize` | копипаста тестов, которые отличаются только данными | декоратор над `def test_...(..., параметр)` |
| фикстура (`@pytest_asyncio.fixture`) | копипаста подготовки (БД, объекты) | тест принимает её имя как аргумент, pytest сам подставляет |
| `Mock` / `AsyncMock` | не хотим дёргать реальный Telegram/сеть в тесте | подставной объект, запоминает вызовы, `AsyncMock` — для `await`-кода |

➡️ **Дальше (Модуль 7):** разберёмся, где в тестах проходит граница между «чистой логикой» (без Telegram, без БД) и «сценарием» (полный путь пользователя с моками) — и почему в проекте есть оба вида тестов.
