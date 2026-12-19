# Anti-Patterns Checklist

Common Python mistakes to catch before merge. Pair with `references/design-patterns.md` (the positive side) and `references/error-handling.md` (validation/exception details).

## Contents

- Infrastructure anti-patterns
- Architecture anti-patterns
- Error-handling anti-patterns
- Resource, type-safety, and testing anti-patterns (pointers to topic refs)
- Pydantic / data-model anti-patterns
- Version-move anti-patterns
- Function-shape anti-patterns
- Logic-shape anti-patterns
- Quick review checklist
- Top gotchas

## Infrastructure anti-patterns

### Scattered timeout/retry logic

```python
# BAD: duplicated everywhere
def fetch_user(user_id):
    try:
        return requests.get(url, timeout=30)
    except Timeout:
        logger.warning("Timeout fetching user")
        return None

def fetch_orders(user_id):
    try:
        return requests.get(url, timeout=30)
    except Timeout:
        logger.warning("Timeout fetching orders")
        return None
```

**Fix:** centralize in a decorator or client wrapper. See `python-infrastructure` → `references/resilience.md`.

```python
@retry(stop=stop_after_attempt(3), wait=wait_exponential_jitter())
def http_get(url: str) -> Response:
    return httpx.get(url, timeout=30)
```

### Double retry

```python
# BAD: retrying at multiple layers
@retry(max_attempts=3)  # application retry
def call_service():
    return client.request()  # client also has retry configured!
```

**Fix:** retry at one layer only. Know your client's defaults.

### Hard-coded configuration

```python
# BAD
DB_HOST = "prod-db.example.com"
API_KEY = "sk-12345"

def connect():
    return psycopg.connect(f"host={DB_HOST}...")
```

**Fix:** typed settings via `pydantic-settings`. See `references/configuration.md`.

```python
from pydantic_settings import BaseSettings
from pydantic import Field

class Settings(BaseSettings):
    db_host: str = Field(alias="DB_HOST")
    api_key: str = Field(alias="API_KEY")

settings = Settings()
```

## Architecture anti-patterns

### Exposed internal types

```python
# BAD: leaking ORM model to API
@app.get("/users/{id}")
def get_user(id: str) -> UserModel:  # SQLAlchemy model
    return db.query(UserModel).get(id)
```

**Fix:** explicit Pydantic response schemas.

```python
@app.get("/users/{id}")
def get_user(id: str) -> UserResponse:
    user = db.query(UserModel).get(id)
    return UserResponse.model_validate(user, from_attributes=True)
```

### Mixed I/O and business logic

```python
# BAD: SQL embedded in business logic
def calculate_discount(user_id: str) -> float:
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    orders = db.query("SELECT * FROM orders WHERE user_id = ?", user_id)
    if len(orders) > 10:
        return 0.15
    return 0.0
```

**Fix:** repository pattern; keep business logic pure.

```python
def calculate_discount(user: User, orders: list[Order]) -> float:
    return 0.15 if len(orders) > 10 else 0.0
```

## Error-handling anti-patterns

### Bare exception handling

```python
# BAD: silent failure
try:
    process()
except Exception:
    pass
```

**Fix:** catch specific exceptions; log or re-raise.

```python
try:
    process()
except ConnectionError as e:
    logger.warning("Connection failed, will retry", error=str(e))
    raise
except ValueError as e:
    logger.error("Invalid input", error=str(e))
    raise BadRequestError(str(e)) from e
```

### Ignored partial failures

```python
# BAD: stops on first error
def process_batch(items):
    results = []
    for item in items:
        result = process(item)  # raises -> batch aborted
        results.append(result)
    return results
```

**Fix:** capture both successes and failures. See `references/error-handling.md`.

```python
def process_batch(items) -> BatchResult:
    succeeded: dict[int, Result] = {}
    failed: dict[int, Exception] = {}
    for idx, item in enumerate(items):
        try:
            succeeded[idx] = process(item)
        except Exception as e:
            failed[idx] = e
    return BatchResult(succeeded=succeeded, failed=failed)
```

### Missing input validation

```python
# BAD: validation deferred
def create_user(data: dict):
    return User(**data)  # crashes deep in code on bad input
```

**Fix:** validate at the boundary with Pydantic.

```python
def create_user(data: dict) -> User:
    validated = CreateUserInput.model_validate(data)
    return User.from_input(validated)
```

## Resource, type-safety, and testing anti-patterns

These have dedicated references — going there avoids two-sources-of-truth drift:

- **Resources** (unclosed files/connections, blocking calls inside `async def`): see `resource-management.md` and the "Async patterns" section of `patterns.md`.
- **Type safety** (missing hints, bare `list` / `dict`): see `type-safety.md`.
- **Testing** (tests that pin implementation, over-mocking, redundant tests): see `testing.md` § What a test is for and § Doubles.

The Quick review checklist below still tracks these for fast review without jumping files.

## Pydantic / data-model anti-patterns

### Using `@dataclass` for any new model

This project is Pydantic-only. Don't add `@dataclass` — use `BaseModel`.

```python
# BAD (this project): @dataclass
from dataclasses import dataclass

@dataclass
class Job:
    id: str
    status: str

# GOOD: Pydantic
from pydantic import BaseModel

class Job(BaseModel):
    id: str
    status: str
```

### Mutable model instances passed across boundaries

Pydantic models are mutable by default. If a value object is shared and must not change, freeze it:

```python
class Coords(BaseModel):
    model_config = {"frozen": True}

    lat: float
    lon: float
```

### Guards for a state the model rules out

Once a value has passed its model, a required field is present and has its declared type. A check for its absence, or a
`.get()` chain over the same data as a raw dict, guards a state that cannot occur: it reads as though it could, and it
hides a real gap behind a quiet default. Read the field, and put any rule the model does not yet hold into the model.

```python
class Job(BaseModel):
    id: str
    owner: User

# BAD: owner is required, and job is validated
name = job.owner.name if job.owner and job.owner.name else "unknown"
name = payload.get("owner", {}).get("name", "unknown")  # the same data, unvalidated

# GOOD: validate once at the boundary, then read
job = Job.model_validate(payload)
name = job.owner.name
```

## Version-move anti-patterns

### Pinning a test's input to an interpreter limit

```python
# BAD: passes on 3.13, means nothing on 3.15
NESTED = "[" * 10_500 + "]" * 10_500   # "past json's recursion limit"

# GOOD: assert the property the code promises, at a size the code bounds itself
NESTED = "[" * (MAX_DEPTH + 1) + "]" * (MAX_DEPTH + 1)
```

The C recursion limit became stack-based in 3.14 (`SKILL.md` § Top gotchas has the measured depths). A test sized against the old limit stops exercising its branch. A limit the code relies on is
the code's own bound, enforced before parsing; a comment that quotes an interpreter measurement names the version and the
arch it was taken on.

### Hand-built checks the stdlib now does

UUID version bits set by hand where `uuid.UUID(int=n, version=8)` exists (3.14), base64 decoded then re-encoded to refuse
a second spelling where `b64decode(…, canonical=True)` exists (3.15). The hand-built form is code to review and test;
replace it in the version-bump follow-up, with a test that the output did not change (measured identical on 100,000
values for the UUID case, and on 100,000 key-shaped strings for base32's `b32decode(text, padded=False, canonical=True)`).

## Function-shape anti-patterns

### Too many arguments (F1)

More than ~3 positional arguments is a signal the function does too much, or that the arguments belong in a model. Use a Pydantic `BaseModel` for the bag.

```python
# BAD
def create_user(name, email, age, country, timezone, language, newsletter): ...

# GOOD
class NewUser(BaseModel):
    name: str
    email: EmailStr
    age: int
    country: str
    timezone: str
    language: str
    newsletter: bool

def create_user(user: NewUser) -> User: ...
```

Keyword-only arguments (`def f(*, a, b, c)`) help when 3 is genuinely needed but call sites would be hard to read positionally.

### Output / mutating arguments (F2)

Functions shouldn't mutate their parameters. Return a new value.

```python
# BAD: mutates the input
def append_footer(report: list[str]) -> None:
    report.append("---\nGenerated by System")

# GOOD: returns a new value
def with_footer(report: list[str]) -> list[str]:
    return [*report, "---\nGenerated by System"]
```

Exception: methods on a class are _expected_ to mutate `self`. The rule is about parameters owned by the caller.

### Flag arguments (F3, related to G15)

Boolean flags almost always mean the function does two things. Split it.

```python
# BAD
def render(is_test: bool) -> str:
    if is_test:
        return render_test_page()
    return render_production_page()

# GOOD — two functions, intent obvious at call site
def render_test_page() -> str: ...
def render_production_page() -> str: ...
```

If the "flag" controls _behavior shape_ (not just a runtime mode), it's worse than a flag — it's a hidden branch in a single function's responsibility.

### Dead functions / unused code (F4, G9)

If it's not called, delete it. No "just in case" code. Git remembers everything; speculative helpers don't.

```python
# Delete unused helpers when you spot them — don't preserve them
# as "might be useful later".
```

`ruff` with rule `F401` (unused imports) and `vulture` for dead code help spot these.

## Logic-shape anti-patterns

### Obscured intent (G16)

Don't be clever. Name the operation.

```python
# BAD: what does this do?
return (x & 0x0F) << 4 | (y & 0x0F)

# GOOD: name the operation
return pack_coordinates(x, y)
```

If a reader has to mentally execute the expression to know its purpose, extract a named function or constant.

### Long `if/elif` chains on type/state (G23)

A growing `if/elif` chain switching on a string/enum is a request for polymorphism — but not always with classes. In Python the lightest answer is usually a **dict dispatch**:

```python
# BAD — will grow forever, every new type needs an edit here
def calculate_pay(employee):
    if employee.type == "SALARIED":
        return employee.salary
    elif employee.type == "HOURLY":
        return employee.hours * employee.rate
    elif employee.type == "COMMISSIONED":
        return employee.base + employee.commission

# GOOD — dict of small functions, open/closed without inheritance
PAY_STRATEGIES: dict[str, Callable[[Employee], float]] = {
    "SALARIED":     lambda e: e.salary,
    "HOURLY":       lambda e: e.hours * e.rate,
    "COMMISSIONED": lambda e: e.base + e.commission,
}

def calculate_pay(employee: Employee) -> float:
    return PAY_STRATEGIES[employee.type](employee)
```

Classes only when each variant has _meaningful state and behavior_ beyond the calculation — usually they don't.

### Tangled / negative conditionals (G28, G29)

Don't make readers parse negation pyramids. Extract or invert.

```python
# BAD: negative + nested
if not user.is_inactive and not user.is_banned:
    if not (user.age < 18):
        send_newsletter(user)

# GOOD: name the positive condition
def is_eligible_for_newsletter(user: User) -> bool:
    return user.is_active and not user.is_banned and user.age >= 18

if is_eligible_for_newsletter(user):
    send_newsletter(user)
```

When a `not` would simplify the structure (`if not error_present` reads worse than `if ok`), reach for the positive name instead.

## Quick review checklist

Before finalizing code, verify:

- [ ] No scattered timeout/retry logic (centralized via decorator)
- [ ] No double retry (app + infrastructure)
- [ ] No hard-coded configuration or secrets
- [ ] No exposed internal types (ORM models, protobufs)
- [ ] No mixed I/O and business logic
- [ ] No bare `except Exception: pass`
- [ ] No ignored partial failures in batches
- [ ] No missing input validation at boundaries
- [ ] No unclosed resources (context managers everywhere)
- [ ] No blocking calls in async code
- [ ] No functions with > 3 positional args (use a Pydantic model)
- [ ] No mutating output arguments
- [ ] No boolean flag parameters (split the function)
- [ ] No dead/unused helpers
- [ ] No clever expressions whose intent isn't obvious from the name
- [ ] No long `if/elif` on type/state (use dict dispatch)
- [ ] No negative conditional pyramids
- [ ] All public functions have type hints
- [ ] Collections have type parameters
- [ ] All structured models are Pydantic (no `@dataclass`)
- [ ] No guard for a state the model already rules out
- [ ] Error paths are tested
- [ ] Edge cases are covered
- [ ] No `object()` sentinel on a 3.15 floor (`sentinel("NAME")`)
- [ ] No module-level constant `dict` on a 3.15 floor (`frozendict`)
- [ ] No `from __future__ import annotations` added to a new module on a 3.14 floor
- [ ] No `if TYPE_CHECKING:` name in a Pydantic field or a FastAPI route
- [ ] No global lazy-import switch

## Top gotchas

- **A mutable default argument is shared across calls** — `def f(x=[])` builds the list once, at definition, so each call
  appends to the same one (measured on 3.15.2: the second `f()` returns two items). Default to `None` and build inside;
  a Pydantic field uses `Field(default_factory=list)`.
- **`python -O` removes every `assert`** (measured on 3.15.2). An `assert` documents an invariant; input validation
  raises.
- **Bare `except:` catches `KeyboardInterrupt`** — silently absorbs Ctrl+C in long-running loops. Always be specific.
- **`is` vs `==` for cached small ints/strings** — `a is b` works for small ints (-5..256) and interned strings, fails unpredictably otherwise. Always `==` for value comparison.
- **`__slots__` breaks pickling, weakref, and multiple inheritance** unless declared exactly right.
