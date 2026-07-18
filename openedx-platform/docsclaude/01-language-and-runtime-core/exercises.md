# Module 01 Exercises

These are predict-then-verify drills. For each exercise: read the code, write your prediction, then run the code (or read the result in the codebase) to check. The struggle is the point — do not skip to the answer.

## Self-Grading Scale

- **0** — Could not form a prediction; the concept is opaque.
- **1** — Prediction was wrong on a key detail; understand the error now.
- **2** — Prediction was mostly right but missed a subtlety.
- **3** — Prediction was correct with a clear explanation.

Aim for 3 on all exercises before moving to Module 02. Score yourself honestly.

---

## Exercise 1: Mutable Defaults in Production Code (15 min)

Open [xmodule/capa_block.py](xmodule/capa_block.py). Search for any method that builds a Python dict or list and returns it.

**Predict**: Does any method in this file use a mutable default argument? If so, what is the bug it would introduce? If not, how does the code avoid it?

**Check**: Search for `def ` followed by a parameter with a `=[]` or `={}` default. Read the surrounding code to understand what would happen if that default were shared.

**Strong answer** (score 3) cites: the specific method and line, the type of the mutable default, and a concrete description of the shared-state bug that would occur. Weak answer (score 1) says "mutable defaults are bad" without a specific example.

---

## Exercise 2: Scope and Rebinding in a Long Function (20 min)

Open [lms/djangoapps/courseware/access.py](lms/djangoapps/courseware/access.py) and read the function `_has_access_to_course` (approximately line 756). It takes a `course_key` parameter.

**Predict**: Inside this function, is the `course_key` name ever rebound to a different object? (That is: does any statement assign to the name `course_key` after it is first received as a parameter?) If yes, where? If no, is there any name in the function that shadows a name in the enclosing module scope?

**Check**: Read the function carefully. Trace every assignment statement.

**Strong answer** cites specific lines and distinguishes "mutation of the object `course_key` points to" from "rebinding the name `course_key`."

---

## Exercise 3: Signal Handler Registration (15 min)

Open [lms/djangoapps/grades/apps.py](lms/djangoapps/grades/apps.py). Read the `ready()` method. Then open one of the signal handler modules it imports.

**Predict**: If the `ready()` method were removed and the grade handler modules were never imported, would grade recalculation after problem submission still work? Why or why not? What specific Python behavior does your answer depend on?

**Check**: The answer depends on how Python's `@receiver` decorator works. The decorator registers the handler with Django's signal dispatcher at import time. No import = no registration = no handler.

**Strong answer** explains: `@receiver` calls `signal.connect()` at decoration time; `connect()` runs at module import time; `ready()` triggers that import; without it the module is never imported and the handler never connected.

---

## Exercise 4: The GIL and Celery (15 min)

Consider this scenario: a course with 10,000 enrolled learners finishes and the instructor wants to generate all certificates. The `generate_certificates` Celery task is triggered for each learner.

**Predict**: Will running this with 4 Celery workers be faster than 1 Celery worker? By approximately what factor? What is the limiting resource — CPU, network/I/O, or GIL?

**Check**: Open [lms/djangoapps/instructor_task/tasks.py](lms/djangoapps/instructor_task/tasks.py) and find `generate_certificates`. Read what it does. Is it CPU-bound (lots of computation) or I/O-bound (lots of database and external HTTP calls)?

**Strong answer** explains: certificate generation is I/O-bound (database reads, S3 or filesystem writes, possibly external API calls for signature rendering). The GIL is not the bottleneck — I/O is. 4 workers should be close to 4x faster, capped by I/O throughput, not CPU. Score 1 if you say "GIL limits parallelism" without specifying whether the work is CPU or I/O bound.

---

## Exercise 5: Closure Capture in XBlock Rendering (20 min)

Open [lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py) and find `make_track_function`. Read the entire function.

**Predict**: What names from the enclosing scope does the inner `function(event_type, event)` close over? Could those names be different values by the time the inner function is called compared to when `make_track_function` is called? When would this matter?

**Check**: Trace what `current_request` refers to. Is it captured at the time `make_track_function` is called, or at the time the inner function executes?

**Strong answer** explains: `current_request` is captured by reference when `make_track_function` creates the closure. Since `crum.get_current_request()` is called during `make_track_function` execution and the result is stored in `current_request` (a local variable), the closure captures that local variable — which is the request at make-time, not call-time. If the request changes (e.g., middleware modifies the request object), the closure would track those changes.

---

## Exercise 6: Opaque Keys and Equality (10 min)

```python
# Illustrative — not from the repo
from opaque_keys.edx.keys import CourseKey

key1 = CourseKey.from_string("course-v1:edX+DemoX+2024")
key2 = CourseKey.from_string("course-v1:edX+DemoX+2024")
key3 = CourseKey.from_string("edX/DemoX/2024")
```

**Predict**: Are `key1 == key2`? Are `key1 is key2`? Are `key1 == key3`?

**Check**: Read the `CourseKey` class (it is in the `opaque_keys` package, installed as a dependency). Look for `__eq__` and `__hash__`.

**Strong answer** explains: `key1 == key2` is True (same course, same format, value equality). `key1 is key2` is False (two separate objects). `key1 == key3` is False (different key formats representing the same logical course but not equal because the format is part of the key identity — the old mongo format is a different key type).

---

## Exercise 7: DRF Serializer Validation Order (20 min)

Open [openedx/core/djangoapps/enrollments/serializers.py](openedx/core/djangoapps/enrollments/serializers.py) and read `CourseEnrollmentSerializer`.

**Predict**: If you construct a `CourseEnrollmentSerializer` with `data={"course_id": "invalid-course-key", "mode": "audit"}`, then call `serializer.is_valid()`, what happens? Does validation fail? If yes, which field fails and why?

**Check**: DRF's `CharField` does not validate course key format — it accepts any string. The enrollment serializer deserializes the string but does not validate that it is a valid `CourseKey`. That validation happens later, at the API layer, when `CourseKey.from_string(course_id)` is called.

**Strong answer** explains where validation does and does not happen, and identifies the security/correctness implication: invalid course keys pass the serializer and only fail when they reach the API layer. Score 1 if you answer only "yes, it fails" or "no, it passes" without explaining which layer catches what.

---

## Exercise 8: Thread-Local State in a Signal Handler (25 min)

Open [lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py) and find any usage of `crum.get_current_request()`. Then open [lms/djangoapps/grades/signals/handlers.py](lms/djangoapps/grades/signals/handlers.py) and find a signal handler that calls a Celery task.

**Predict**: If the signal handler in grades tried to call `crum.get_current_request()` to get the user's IP address for logging, would it work? What about inside the Celery task that the handler dispatches?

**Check**: Signal handlers run in the same thread as the request. Celery tasks run in a worker process with no request. `crum.get_current_request()` returns `None` in Celery workers.

**Strong answer** distinguishes: the handler (synchronous, same thread as request, `get_current_request()` works) from the Celery task (separate process, no request context, `get_current_request()` returns `None`). Identifies the correct fix: pass the needed data as task arguments, not reading from thread-local state inside the task.

---

## Predicted Output Drills

For each snippet, write the output before running. Then verify.

**Drill A**:
```python
# Illustrative — not from the repo
x = {"a": 1}
y = x
y["b"] = 2
print(len(x))
```
Expected output: `2`. Why: `y` and `x` reference the same dict object.

**Drill B**:
```python
# Illustrative — not from the repo
def f(items=[]):
    items.append(1)
    return items

print(f())
print(f())
print(f())
```
Expected output: `[1]`, `[1, 1]`, `[1, 1, 1]`. Why: the default list is shared.

**Drill C**:
```python
# Illustrative — not from the repo
count = 0
def increment():
    count += 1
increment()
```
Expected: `UnboundLocalError`. Why: assignment in function body makes `count` local; reading it before assignment fails.

**Drill D**:
```python
# Illustrative — not from the repo
fns = [lambda: i for i in range(3)]
print([f() for f in fns])
```
Expected: `[2, 2, 2]`. Why: all lambdas close over the same `i` variable, which is `2` after the loop.
