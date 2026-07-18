# Type System Essentials: Annotations and Runtime Contracts

Official references: [Python typing module](https://docs.python.org/3/library/typing.html) | [mypy docs](https://mypy.readthedocs.io/)

Python's type system is two things: static annotations (checked by mypy or pyright at CI time) and runtime contracts (enforced by validation libraries, `isinstance` checks, and serializer validation). This codebase uses both, often in the same code path. The critical skill is knowing which layer is doing the checking and what happens if invalid data bypasses it.

## Type Annotations: What They Are and Are Not

Type annotations in Python are metadata. At runtime, they are stored in `__annotations__` but have no effect on program execution. A function annotated to accept `int` will happily accept a string at runtime unless something explicitly checks.

```python
# Illustrative — not from the repo
def get_enrollment(user_id: int) -> dict:
    ...

get_enrollment("not-an-int")  # Python does not complain at runtime
```

The annotations only matter if a static type checker (mypy, pyright) runs against the code, or if a runtime contract (DRF serializer, `isinstance` check, Pydantic model) validates inputs at a system boundary.

The [mypy.ini](mypy.ini) in the repo root configures mypy. It is not a strict config — many modules are excluded or have `ignore_errors = True`. This means mypy is aspirational here: it catches some errors, but the type coverage is incomplete.

## `from __future__ import annotations`

This import changes the behavior of annotations from Python 3.10+ behavior to lazy evaluation (strings rather than evaluated expressions). It allows forward references:

```python
# Illustrative — not from the repo
from __future__ import annotations

class Node:
    def get_next(self) -> Node:  # Works even though Node is not fully defined yet
        ...
```

Without `from __future__ import annotations`, `-> Node` in the above would raise `NameError` because `Node` is not yet defined when the function definition executes. Look for this import in [lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py) — it appears at the top because that module has forward references in its type annotations.

## `Optional`, `Union`, and `|`

Three equivalent ways to express "this can be None":

```python
# Illustrative — not from the repo
from typing import Optional, Union

def f(x: Optional[str]) -> None: ...        # Python 3.5+ style
def g(x: Union[str, None]) -> None: ...     # Equivalent, more explicit
def h(x: str | None) -> None: ...           # Python 3.10+ syntax
```

In this codebase, you will see all three depending on when the code was written. `Optional[X]` is `Union[X, None]` — it does not mean "optional parameter," it means "can be None." This trips up engineers coming from TypeScript, where `?` means optional and `| null` means nullable.

## `isinstance` as a Runtime Contract

The dominant runtime contract mechanism in this codebase is `isinstance`. When the code does:

```python
# From lms/djangoapps/courseware/access.py (approximately)
if isinstance(obj, CourseBlock):
    return _has_access_course(user, action, obj)
```

This is dispatching behavior based on the actual type of `obj` at runtime. The function `has_access` in [lms/djangoapps/courseware/access.py:139](lms/djangoapps/courseware/access.py#L139) is a type-dispatch function: it accepts several different types of objects and dispatches to specialized functions based on `isinstance` checks.

This pattern is effective but has a maintenance cost: every new type that should be handled by `has_access` requires a new branch. The function is already long. A more extensible approach (not used here) would be Python's `functools.singledispatch`.

## DRF Serializers as Validation Layer

The most important runtime contract mechanism for HTTP boundaries is the Django REST Framework serializer. Serializers do three things:

1. **Validate incoming data** — raise `ValidationError` if the data is malformed.
2. **Deserialize** — convert JSON/form data to Python objects.
3. **Serialize** — convert Python objects to JSON-safe data.

From [openedx/core/djangoapps/enrollments/serializers.py](openedx/core/djangoapps/enrollments/serializers.py):

```python
# Quoted from openedx/core/djangoapps/enrollments/serializers.py (approximately lines 35-70)
class CourseSerializer(serializers.Serializer):
    course_id = serializers.CharField(source="id")
    course_name = serializers.CharField(source="display_name_with_default")
    enrollment_start = serializers.DateTimeField(format=None)
    enrollment_end = serializers.DateTimeField(format=None)
    ...
    invite_only = serializers.BooleanField(source="invitation_only")
```

The `source="id"` argument means: when serializing, look for `obj.id` rather than `obj.course_id`. This is the most common source of confusion in DRF — the field name and the source attribute name can differ.

Serializers are where untrusted input becomes trusted. If a view calls `serializer.is_valid(raise_exception=True)`, then `serializer.validated_data` is a Python dict with types you can rely on. If the view accesses `request.data` directly without going through a serializer, that data is unvalidated.

## The `opaque_keys` Library: Domain-Level Types

This codebase uses the `opaque_keys` library to represent course and block identifiers as typed objects rather than strings. A `CourseKey` is not a string — it is an object that parses a course ID string into structured parts (org, course, run) and validates it.

```python
# Illustrative — not from the repo
from opaque_keys.edx.keys import CourseKey

key = CourseKey.from_string("course-v1:edX+DemoX+2024")
key.org    # "edX"
key.course # "DemoX"
key.run    # "2024"
```

The reason this matters is that course IDs have two historical formats: the old mongo format (`edX/DemoX/2014T2`) and the new split-modulestore format (`course-v1:edX+DemoX+2024`). `CourseKey.from_string` handles both and returns the appropriate subclass. Code that manipulates course IDs as raw strings loses this format-abstraction and tends to fail on one or the other format.

Throughout this codebase, you will see `course_key` parameters typed as `CourseKey` and functions that raise if given a string. This is a domain invariant: course identity is represented as a typed object, not a string.

> **Senior aside:** *The opaque key library is an example of using the type system to enforce a domain invariant. The fact that `CourseKey.from_string` can fail with `InvalidKeyError` is a feature — it surfaces the bug at the point of parsing rather than silently passing malformed keys through the system.*

## `@dataclass` and `attrs`

This codebase uses both `dataclasses` (stdlib) and `attrs` for data-holder objects. The distinction is minor for a reader:

- `@dataclass` — generated `__init__`, `__repr__`, `__eq__`. Available in stdlib since Python 3.7.
- `attrs` — similar but older, more feature-rich (validators, converters, slots). The `attrs` library was the inspiration for `dataclasses`.

In [lms/djangoapps/grades/course_grade.py](lms/djangoapps/grades/grades.py), look for the `CourseGrade` class and note whether it uses `@dataclass` or `attrs`. The choice affects how equality comparison works and whether instances are hashable by default.

The `openedx_events` library that fires cross-service events uses `attrs` data classes for its event payloads — for example, `CourseEnrollmentData` in [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py) around the `enroll` method.

## Pitfall Checklist

- `Optional[str]` is not the same as a parameter with a default value. `def f(x: Optional[str])` still requires the caller to pass an argument (or explicitly pass `None`). Use `def f(x: Optional[str] = None)` for optional parameters.
- Type annotations are not enforced at runtime. `x: int = "hello"` will not raise.
- `Union[X, Y]` and `X | Y` are equivalent in behavior; `X | Y` requires Python 3.10+ outside of `from __future__ import annotations`.
- DRF serializer `validated_data` is only populated after `is_valid()` is called. Accessing it before raises `AssertionError`.
- `isinstance(x, SomeModel)` does not check database state — it only checks the Python type. A Django model instance is always an instance of its class regardless of whether it has been saved.
- `CourseKey.from_string` raises `InvalidKeyError` on malformed input. Always catch this at system boundaries (HTTP handlers, management commands) and return a 400 response, not a 500.
- `isinstance` does not protect against duck-typed imposters. If you have a function that takes "a course-like object," `isinstance(obj, CourseOverview)` will reject a `CourseBlock` that has all the same attributes.
- `from __future__ import annotations` affects all annotations in the file — it makes them lazy strings, which can break code that inspects `__annotations__` at runtime expecting actual types (not strings).
- `Any` in a type annotation silences the type checker for that value. Avoid it in new code. Every `Any` is a silent contract violation waiting to happen.
- DRF's `SerializerMethodField` is not validated by the serializer's validation logic. The method can return anything and it will be included in the output unchecked.

## Drills

1. Open [openedx/core/djangoapps/enrollments/serializers.py](openedx/core/djangoapps/enrollments/serializers.py). Find `CourseEnrollmentSerializer`. What model does it serialize? What is the `source` of the `user` field? Write a one-sentence explanation of why `source` differs from the field name.

2. Open [lms/djangoapps/courseware/access.py:139](lms/djangoapps/courseware/access.py#L139). Read the `has_access` function. It dispatches on type using `isinstance`. List all the types it dispatches on. What happens if you pass a type that is not handled?

3. Find any function in this codebase that accepts a `course_key` parameter. Check whether it validates that the argument is a `CourseKey` instance (not a string). If it does not validate, construct a scenario where passing a raw string would cause a silent bug.

4. Open [mypy.ini](mypy.ini). Read the configuration. How strict is the type checking? Find a module that is excluded from mypy checking. Read that module and identify one type annotation that mypy would flag if it were checked.

5. Find a usage of `attrs` data classes in the `openedx_events` event payloads referenced in [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py). What validation do `attrs` validators perform on the event data? What happens if an invalid value is passed to an `attrs`-validated field?
