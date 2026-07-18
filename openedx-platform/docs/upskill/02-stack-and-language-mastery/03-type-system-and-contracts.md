# Type System And Contracts

## Python contracts in a mostly dynamic codebase

This repo relies more on runtime contracts than static typing.

Real contracts:

- URL patterns constrain path shapes: `openedx/core/djangoapps/enrollments/urls.py:19-36`
- Serializer field declarations define API output shape: `openedx/core/djangoapps/enrollments/serializers.py:34-139`
- Django models define persistence invariants: `notifications/models.py:64-70`, `180-205`
- Entry points define plugin contracts: `pyproject.toml:11-52`

What juniors usually miss:

- Dynamic does not mean contract-free.
- A serializer is a contract.
- A queryset filter can be a permission contract.

What seniors check:

- Which consumers rely on this shape?
- Is this contract versioned or explicitly unstable?
- Does this change alter authorization semantics or only data shape?

Repo-specific examples:

- Unstable BFF contract warning: `lms/djangoapps/course_home_api/urls.py:20-22`
- Stable-enough notification list shape documented in view docstring: `notifications/views.py:44-73`

Drill:

Pick one field from `CourseEnrollmentSerializer` and trace where it is sourced from.
