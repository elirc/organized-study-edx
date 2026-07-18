# Type System Power Tools: Protocols, Generics, and Advanced Patterns

Official references: [PEP 544 – Protocols](https://peps.python.org/pep-0544/) | [PEP 673 – Self type](https://peps.python.org/pep-0673/) | [PEP 695 – Type aliases](https://peps.python.org/pep-0695/)

The advanced type system features in Python 3.12 — Protocols, TypedDict, Generic, and the new type alias syntax — appear in this codebase primarily in the XBlock runtime, the openedx-events library, and the newer API modules. Understanding them demystifies code that looks like "magic" and lets you write library-quality abstractions.

## Protocols: Structural Subtyping

A `Protocol` describes an interface by structure, not by inheritance. Any class that has the required methods and attributes satisfies the protocol, without needing to explicitly inherit from it.

```python
# Illustrative — not from the repo
from typing import Protocol

class Gradeable(Protocol):
    def get_score(self) -> float: ...
    def get_max_score(self) -> float: ...

def compute_percentage(item: Gradeable) -> float:
    return item.get_score() / item.get_max_score() * 100

# Any class with get_score and get_max_score works — no inheritance required
```

In [xmodule/capa_block.py](xmodule/capa_block.py), the `ScorableXBlockMixin` from XBlock is a structural interface — any XBlock that implements the scoring methods is treated as scorable by the grading system. Look at the import:

```python
# From xmodule/capa_block.py (approximately line 40)
from xblock.scorable import ScorableXBlockMixin, Score, ShowCorrectness
```

`ScorableXBlockMixin` is not a Protocol in the strict typing sense — it is a mixin class. But the intent is the same: it defines the interface that grading infrastructure expects. The difference is that the mixin uses inheritance, while a Protocol would use structural typing.

The `openedx.core.types` module defines protocols used in this codebase. Open [openedx/core/types.py](openedx/core/types.py) (if it exists) and read the `User` type alias — many functions annotate `user: UserType` to avoid importing the full Django `User` model at the module level. This breaks potential circular imports and makes the interface clearer.

## `TypedDict`: Typed Dictionaries

`TypedDict` lets you describe the expected shape of a Python dictionary with static type information:

```python
# Illustrative — not from the repo
from typing import TypedDict

class EnrollmentData(TypedDict):
    user_id: int
    course_key: str
    mode: str
    is_active: bool
```

This is useful at serializer boundaries: DRF's `validated_data` is typed as `dict` by default, which loses all type information. Using `TypedDict` with a cast gives the type checker something to work with downstream.

In this codebase, `TypedDict` is not used systematically — instead, `attrs` data classes (through `openedx_events`) serve a similar purpose for event payloads. The `CourseEnrollmentData` object passed to `COURSE_ENROLLMENT_CREATED.send_event(...)` is an `attrs` class, which gives both static typing and runtime validation.

## Generics

A generic class or function is parameterized by a type variable:

```python
# Illustrative — not from the repo
from typing import TypeVar, Generic

T = TypeVar('T')

class Result(Generic[T]):
    def __init__(self, value: T, error: str | None = None):
        self.value = value
        self.error = error

result: Result[int] = Result(42)
result: Result[str] = Result("ok")
```

In this codebase, generics appear primarily in the XBlock field system and in DRF serializer internals. The `KvsFieldData` in [openedx/core/djangoapps/xblock/runtime/runtime.py](openedx/core/djangoapps/xblock/runtime/runtime.py) uses the XBlock field data interface, which is generic over the storage backend.

The `CourseGradeFactory.GradeResult` namedtuple in [lms/djangoapps/grades/course_grade_factory.py](lms/djangoapps/grades/course_grade_factory.py) is a simpler approach to the same problem — a typed container without full generic machinery:

```python
# From lms/djangoapps/grades/course_grade_factory.py (approximately line 20)
GradeResult = namedtuple('GradeResult', ['student', 'course_grade', 'error'])
```

`namedtuple` predates dataclasses and generics but remains common in this codebase because it was the right tool when this code was written and nobody has refactored it yet.

## `TYPE_CHECKING` for Import-Time Clarity

The `TYPE_CHECKING` constant is `False` at runtime and `True` only when a type checker processes the file. It is used to import types that would cause circular imports at runtime:

```python
# Illustrative — not from the repo
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from lms.djangoapps.courseware.access import HasAccessResult
    # This import only runs during type checking, not at runtime
    # It avoids a circular import that would occur at runtime

def check(result: 'HasAccessResult') -> bool:  # Forward reference as string
    ...
```

Search for `TYPE_CHECKING` in the codebase — you will find it in the newer modules where the team has been more careful about import-time costs and circular dependencies. Its absence in older modules is why those modules have long chains of deferred imports.

## `@overload` for Multiple Signatures

The `@overload` decorator documents that a function has different type signatures for different input types:

```python
# Illustrative — not from the repo
from typing import overload

@overload
def get_key(key: str) -> CourseKey: ...
@overload
def get_key(key: CourseKey) -> CourseKey: ...

def get_key(key):  # Actual implementation — accepts both
    if isinstance(key, str):
        return CourseKey.from_string(key)
    return key
```

In [lms/djangoapps/utils.py](lms/djangoapps/utils.py), look for `_get_key` — the utility function used throughout the grades system to accept either a string or a key object. It is not decorated with `@overload` (it predates the pattern in this codebase), but the intention is the same: accept either type and return the right type.

## The `attrs` Data Model in `openedx-events`

The `openedx-events` library uses `attrs` for event payloads. This matters because `attrs` classes have:

- **Validators** that run at construction time, providing runtime contract enforcement.
- **`__eq__` by default** based on field values, not identity.
- **`frozen=True` option** for immutable instances.

The enrollment event payload used in [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py) around line 795:

```python
# Quoted from common/djangoapps/student/models/course_enrollment.py (approximately lines 793-812)
COURSE_ENROLLMENT_CREATED.send_event(
    enrollment=CourseEnrollmentData(
        user=UserData(
            pii=UserPersonalData(
                username=user.username,
                email=user.email,
                name=user.profile.name,
            ),
            id=user.id,
            is_active=user.is_active,
        ),
        course=course_data,
        mode=enrollment.mode,
        is_active=enrollment.is_active,
        creation_date=enrollment.created,
    )
)
```

The nested `attrs` structure (`CourseEnrollmentData` containing `UserData` containing `UserPersonalData`) is a schema for the event. If any required field is missing or has the wrong type, `attrs` raises `TypeError` at construction time — before the event fires. This is the validation layer for cross-service events.

> **Senior aside:** *The `attrs`-based event schema is a versioned contract. When this event is consumed by another service, both sides must agree on the schema. Changing `CourseEnrollmentData` without a version bump breaks consumers. This is why the schema classes live in a separate package (`openedx-events`) that both producers and consumers depend on.*

## Pitfall Checklist

- `Protocol` requires `from typing import Protocol` (Python 3.8+) or `from typing_extensions import Protocol` for older Python.
- Structural subtyping with `Protocol` is only checked by the static type checker. At runtime, any object can be passed — the check is static-only.
- `TypedDict` does not validate at runtime. `MyDict(x=1, y="wrong-type")` will not raise — it is static information only.
- `TYPE_CHECKING` imports are invisible to the runtime. You cannot use them for `isinstance` checks.
- `@overload` definitions are ignored at runtime — only the actual implementation runs. The `@overload` blocks exist for the type checker's benefit only.
- `Generic[T]` classes require the type variable to be declared at class scope. Forgetting `TypeVar` before `Generic[T]` raises `NameError`.
- `attrs.define` with `frozen=True` makes instances immutable — any attribute assignment raises `FrozenInstanceError`. Do not confuse frozen attrs classes with regular dataclasses, which are mutable by default.
- `namedtuple` fields are positional. `GradeResult(student, course_grade, error)` works, but `GradeResult(course_grade=cg, student=s, error=e)` requires keyword arguments. Changing field order breaks positional callers silently.
- `from __future__ import annotations` combined with `TYPE_CHECKING` imports can cause issues if any code in the module inspects `__annotations__` at runtime (e.g., `attrs` with `auto_attribs=True`).
- The type checker is not authoritative. If mypy says it's fine but the tests fail, trust the tests.

## Drills

1. Open [openedx/core/djangoapps/xblock/runtime/runtime.py](openedx/core/djangoapps/xblock/runtime/runtime.py). Find the `TYPE_CHECKING` block. List the imports it contains. For each, explain: why would this import cause a circular dependency if placed at module level?

2. Find the definition of `CourseEnrollmentData` and `UserData` in the `openedx-events` package (installed as a dependency, look in site-packages or the source repo). What `attrs` validators does `UserData` apply? What happens if you pass `id=None`?

3. Find `_get_key` in [lms/djangoapps/utils.py](lms/djangoapps/utils.py). Read the implementation. What would an `@overload`-decorated version of this function look like? Write the type signatures (not the implementation) as illustrative code.

4. Open [lms/djangoapps/grades/course_grade_factory.py](lms/djangoapps/grades/course_grade_factory.py) and find the `GradeResult` namedtuple. Rewrite it as a `TypedDict`. What is gained? What is lost? Under what conditions is each approach better?

5. Search for `Protocol` in the codebase. If you find usages, read them. If not, identify a function that takes a "duck-typed" argument (described only in a docstring) and write the `Protocol` that would formally describe the interface.
