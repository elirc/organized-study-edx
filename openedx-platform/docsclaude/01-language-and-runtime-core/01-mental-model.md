# Python Mental Model: Names, Objects, and Scope

Official reference: [Python Data Model](https://docs.python.org/3/reference/datamodel.html)

The Python mental model that matters for this codebase is built from four primitives: **names are not variables**, **everything is an object**, **scope is lexical not dynamic**, and **mutability is about the object not the name**. Getting these four right lets you predict behavior before running code.

## Names vs. Objects

In Python, `x = 5` does not create a variable named `x` that holds `5`. It creates an integer object with value `5` and binds the name `x` to it. The name and the object are separate things.

```python
# Illustrative — not from the repo
a = [1, 2, 3]
b = a          # b is bound to the SAME list object, not a copy
b.append(4)
print(a)       # [1, 2, 3, 4] — a and b point to the same object
```

This distinction matters throughout the codebase. In [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py), the `enroll` classmethod takes `user` as a parameter. That name is bound to the user object — if the method modifies `user.profile`, the caller sees the modification, because there is one object with multiple names.

## Mutable Default Arguments

The single most common Python bug in production code. When a default argument is mutable (a list or dict), it is created once at function definition time and shared across all calls that use the default.

```python
# Illustrative — not from the repo
def add_item(item, container=[]):  # The list is created ONCE
    container.append(item)
    return container

add_item(1)  # [1]
add_item(2)  # [1, 2] — not [2], because it's the same list
```

The correct pattern (which you will see throughout this codebase) uses `None` as the sentinel:

```python
# Illustrative — not from the repo
def add_item(item, container=None):
    if container is None:
        container = []
    container.append(item)
    return container
```

In [xmodule/capa_block.py](xmodule/capa_block.py), look at any method that builds a result dictionary. They almost universally use `{}` inside the function body rather than as a default, precisely to avoid this trap.

## Scope: LEGB

Python resolves names in this order: **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in. The important rules:

1. Assigning to a name inside a function makes it local, even if a global with that name exists.
2. Reading a name that is not local walks outward through enclosing scopes.
3. `global x` and `nonlocal x` explicitly override the assignment rule.

```python
# Illustrative — not from the repo
count = 0

def increment():
    count = count + 1  # UnboundLocalError: assignment makes count local,
                       # but the right-hand side reads it before assignment

def increment_fixed():
    global count
    count = count + 1
```

In this codebase, the pattern that catches juniors is the closure over a loop variable:

```python
# Illustrative — not from the repo
handlers = []
for event in ['created', 'updated', 'deleted']:
    handlers.append(lambda: print(event))  # All three print 'deleted'

# Fix: capture the variable with a default argument
handlers = []
for event in ['created', 'updated', 'deleted']:
    handlers.append(lambda e=event: print(e))
```

You will see the correct pattern used in [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py) — signal receivers are defined at module scope, not in a loop, specifically to avoid this trap.

## Closures

A closure is a function that captures variables from its enclosing scope. The capture is by reference, not by value — which is why the loop variable trap above exists.

```python
# Illustrative — not from the repo
def make_multiplier(n):
    def multiply(x):
        return x * n  # n is captured from make_multiplier's scope
    return multiply

double = make_multiplier(2)
double(5)  # 10
```

In [lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py), look for `make_track_function` — a factory function that returns a closure. The returned function captures `current_request` from the outer scope, binding the request context to tracking calls made later in the XBlock render cycle.

> **Senior aside:** *Closures are how you inject context without threading it through every function parameter. The risk is that the captured variable can change after the closure is created — always check whether the captured variable is mutated later.*

## Identity vs. Equality

`is` tests object identity (same object in memory). `==` tests equality (the `__eq__` method). They are not interchangeable.

The critical case in this codebase: `None` checks. Use `is None` and `is not None`, never `== None`. The reason is that `== None` calls `__eq__` on the object, and Django QuerySets and some other objects override `__eq__` in ways that produce unexpected results.

```python
# Illustrative — not from the repo
queryset = MyModel.objects.all()
if queryset == None:  # Calls queryset.__eq__(None), may issue a database query
    pass

if queryset is None:  # Tests identity, never queries the database
    pass
```

In [openedx/core/djangoapps/enrollments/api.py](openedx/core/djangoapps/enrollments/api.py), every check against `None` for return values uses `is None`. This is consistent with Django convention and it is also correct Python.

## `__init__` vs. `__new__` vs. Metaclasses

The XBlock framework uses metaclasses extensively for field registration. You do not need to implement metaclasses, but you need to read code that uses them.

`__new__` creates the object; `__init__` initializes it. Metaclasses control how the *class itself* is created. In XBlock:

```python
# Illustrative — not from the repo
class MyXBlock(XBlock):
    title = String(default="", scope=Scope.content)
    # String() is an XBlock field descriptor.
    # The XBlock metaclass collects these descriptors at class definition time,
    # registers them, and replaces them with descriptor protocol objects.
```

When you see `XBlock` subclasses with field declarations that look like class attributes, those are not class attributes in the usual sense — they are descriptors whose `__get__` and `__set__` methods redirect to the field storage backend. This is why reading `block.title` can trigger a database lookup.

## `@classmethod`, `@staticmethod`, and `@property`

In this codebase:

- `@classmethod` is used heavily in Django models for factory methods and queryset operations. `CourseEnrollment.enroll(...)` at [common/djangoapps/student/models/course_enrollment.py:675](common/djangoapps/student/models/course_enrollment.py#L675) is a classmethod — it creates enrollment records without needing an instance.
- `@staticmethod` is used for utility functions logically grouped with a class but not needing `self` or `cls`.
- `@property` is used to expose computed attributes. `CourseEnrollment.course_overview` in the same file is a `@cached_property` — it computes once and caches on the instance.

The difference between `@property` and `@cached_property` matters for performance: `@property` recalculates on every access; `@cached_property` stores the result on the instance dict after the first call, bypassing the descriptor on subsequent accesses.

## Pitfall Checklist

- Mutating a list or dict passed as an argument modifies the caller's object — Python does not copy arguments.
- `x = x + 1` inside a function without `global x` raises `UnboundLocalError` if `x` is a module-level name.
- `[] == []` is `True` but `[] is []` is `False` — two distinct empty list objects.
- `None == 0` is `False`, but `0 is False` is also `False` — do not conflate falsy with `None` or `False`.
- Default mutable arguments are shared across all calls: use `None` as the sentinel.
- Closure over a loop variable captures the variable, not its current value — use a default argument to capture by value.
- `@cached_property` stores the result in the instance `__dict__`, so it can be cleared with `del instance.prop`. If the instance's `__dict__` is read-only (e.g., Django model slots), `@cached_property` silently falls back to `@property` behavior.
- `is` for `None` checks; `==` for value equality. Never swap them.
- Django's `QuerySet.__eq__` is defined to be `False` against non-QuerySet objects, not to issue a query — but `bool(queryset)` does issue a query. These are different operations.
- Augmented assignment (`x += y`) on an immutable type (str, int, tuple) rebinds the name; on a mutable type (list) it mutates in place. `x = x + y` always rebinds.
- `del x` removes the name binding, not the object. The object persists until all references are gone.

## Drills

1. Open [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py) and find `enrollment_counts`. What type does it return? Is that a mutable or immutable type? What happens if a caller modifies the return value?

2. Find any function in [lms/djangoapps/courseware/access.py](lms/djangoapps/courseware/access.py) that takes a `course_key` parameter and also has a local variable named `course_key`. Read both usages carefully. Are they the same object? Trace how the rebinding (if any) happens.

3. Find a `@cached_property` usage in [common/djangoapps/student/models/course_enrollment.py](common/djangoapps/student/models/course_enrollment.py). What is the cost of the first access vs. subsequent accesses? Under what condition would the cached value go stale?

4. In [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py), find a `@receiver` decorated function. Explain: is this a closure? What names from the module scope does it reference? Could any of them change after the handler is registered?

5. Open [xmodule/capa_block.py](xmodule/capa_block.py) and find any method that builds a dictionary of results. Verify that it constructs a fresh dict each call rather than reusing a default. Then find the method that returns that dictionary to callers — does it copy it, or return the internal dict directly?
