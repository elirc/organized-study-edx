# DRF Serializers and Views

Official reference: [Django REST Framework](https://www.django-rest-framework.org/)

DRF is the API layer for this platform. Every REST API endpoint used by the MFEs and by third-party integrations goes through DRF views and serializers. Understanding how they work — not just how to use them — is essential for reading the enrollment, grades, user, and courseware APIs.

## `Serializer` vs. `ModelSerializer`

`Serializer` is the base class — you define fields explicitly. `ModelSerializer` is a subclass that auto-generates fields from a model's definition. In this codebase, both are used:

- `CourseSerializer` in [openedx/core/djangoapps/enrollments/serializers.py](openedx/core/djangoapps/enrollments/serializers.py) inherits from `serializers.Serializer` (base class). Every field is declared manually. This is appropriate when the serialized shape does not match the model directly.
- `CourseEnrollmentSerializer` in the same file inherits from `serializers.ModelSerializer`. The `Meta.model = CourseEnrollment` and `Meta.fields = [...]` auto-generate most fields, while custom fields like `course_details = CourseSerializer(source="course_overview")` override specific fields.

The `source` argument in a serializer field tells DRF which attribute of the object to read (for serialization) or write (for deserialization). `source="course_overview"` means: when serializing, get `obj.course_overview` and pass it to `CourseSerializer`.

## Validation Flow

DRF validation runs in this order when `serializer.is_valid()` is called:

1. **Field-level validation**: each field's `to_internal_value()` runs, converting the raw input to a Python type and checking field-level constraints (max_length, required, etc.).
2. **Field-level `validate_<field>` methods**: `validate_course_id(value)` on the serializer runs after the field converts the value.
3. **Object-level `validate(data)`**: runs after all field validations pass, with the full validated data dict. Cross-field validation goes here.
4. **If all pass**: `serializer.validated_data` is populated.

If any step fails, `ValidationError` is raised and `is_valid()` returns `False`. The errors are stored in `serializer.errors` as a dict mapping field names to error messages.

```python
# Illustrative — not from the repo
class EnrollmentSerializer(serializers.Serializer):
    course_id = serializers.CharField()
    mode = serializers.CharField()

    def validate_course_id(self, value):
        try:
            CourseKey.from_string(value)
        except InvalidKeyError:
            raise serializers.ValidationError("Invalid course key format")
        return value

    def validate(self, data):
        if data['mode'] == 'verified' and not self.context.get('payment_confirmed'):
            raise serializers.ValidationError("Verified mode requires payment")
        return data
```

This pattern — validate the course key format in a field-level validator — is the right place for it. Without `validate_course_id`, an invalid course key passes the serializer and fails later at the API layer with a less clear error message.

The codebase does NOT consistently add course key validation in serializers. Some views call `CourseKey.from_string()` directly and catch `InvalidKeyError` themselves. This is inconsistent but functional — a refactoring opportunity.

## `SerializerMethodField`

`SerializerMethodField` delegates field serialization to a method:

```python
# From openedx/core/djangoapps/enrollments/serializers.py (approximately)
class CourseSerializer(serializers.Serializer):
    course_modes = serializers.SerializerMethodField()

    def get_course_modes(self, obj):
        course_modes = CourseMode.modes_for_course(obj.id, ...)
        return [ModeSerializer(mode).data for mode in course_modes]
```

The convention is: if the field is named `course_modes`, the method must be named `get_course_modes`. DRF looks for `get_<field_name>` automatically.

The important characteristic of `SerializerMethodField` is that it is **read-only**. It is only used for serialization (output), not deserialization (input validation). If you need a computed field that is also writable, you need a different approach.

## Nested Serializers and the N+1 Risk

When `CourseEnrollmentSerializer` uses `CourseSerializer(source="course_overview")`, DRF accesses `enrollment.course_overview` during serialization. If the enrollments were loaded without `select_related('course_overview')`, this triggers one database query per enrollment — the N+1 problem.

This is the serializer's hidden performance trap: the serializer looks innocent in isolation, but its behavior at scale depends on whether the view pre-fetched the related objects.

The fix is always in the view, not the serializer:

```python
# Illustrative — not from the repo
class EnrollmentListView(APIView):
    def get(self, request):
        enrollments = CourseEnrollment.objects.filter(
            user=request.user
        ).select_related('course_overview')  # Pre-fetch to avoid N+1
        serializer = CourseEnrollmentSerializer(enrollments, many=True)
        return Response(serializer.data)
```

> **Senior aside:** *Nested serializers are a good readability tool but a common performance trap. Whenever you write a serializer that accesses a related object, add a comment or docstring noting which related objects need to be prefetched by the view. This is documentation of a coupling that has no static enforcement.*

## DRF Error Responses

DRF maps exceptions to HTTP responses through its exception handler. The default behavior:

- `ValidationError` → 400 Bad Request with field errors
- `AuthenticationFailed` → 401 Unauthorized
- `PermissionDenied` → 403 Forbidden
- `NotFound` → 404 Not Found
- Unhandled exceptions → 500 (if `DEBUG=False`)

The `DeveloperErrorViewMixin` in [openedx/core/lib/api/view_utils.py](openedx/core/lib/api/view_utils.py) is a mixin used in many LMS/CMS views to customize error handling. It converts developer-facing exception details into structured JSON responses, useful for debugging API integration. Find it and read how it modifies the error response format.

## `@api_view` for Function-Based Views

Not every view is a class. Some use `@api_view`:

```python
# Illustrative — not from the repo
from rest_framework.decorators import api_view
from rest_framework.response import Response

@api_view(['GET', 'POST'])
def my_view(request):
    return Response({'result': 'ok'})
```

In this codebase, `@api_view` is used for simpler views that do not need the full class structure. Look for it in [lms/djangoapps/courseware/views/views.py](lms/djangoapps/courseware/views/views.py) and [lms/djangoapps/courseware/block_render.py](lms/djangoapps/courseware/block_render.py). The `@api_view` decorator wraps a function in DRF's `APIView` machinery, giving it authentication, permission, and throttle checking.

## `drf-spectacular` for API Documentation

The codebase uses `drf-spectacular` to auto-generate OpenAPI schema. The decorators `@extend_schema`, `@extend_schema_view`, and `OpenApiParameter` appear in the newer views:

```python
# From cms/djangoapps/contentstore/views/course.py (approximately)
@extend_schema(
    parameters=[OpenApiParameter('course_id', str, description='Course ID')],
    responses={200: OpenApiResponse(description='Course details')}
)
def get_course(request, course_id):
    ...
```

These decorators are metadata — they do not affect runtime behavior, only the generated API docs. However, they are useful for understanding what a view expects as input and returns as output, especially for views with complex signatures.

## Pitfall Checklist

- `serializer.save()` calls `create()` if the serializer has no instance, or `update()` if it does. If neither is implemented, DRF raises `NotImplementedError`. `ModelSerializer` implements both automatically.
- `serializer.data` triggers serialization. Accessing it before `is_valid()` on a serializer with `data=request.data` raises `AssertionError`.
- Field `required=True` (the default) means the field must be present in input. `allow_null=True` means the field can be `null`/`None`. These are independent settings.
- Serializer context is not automatically passed to nested serializers — you must pass `context=self.context` when instantiating a nested serializer manually.
- `many=True` wraps the serializer in a `ListSerializer`. The error format changes: errors become a list of dicts (one per item) instead of a single dict.
- `validated_data` contains Python types, not the raw input strings. After `is_valid()`, `validated_data['enrollment_start']` is a `datetime`, not a string.
- `@api_view` with only `['GET']` will return 405 Method Not Allowed for POST. DRF does not silently ignore wrong methods.
- DRF's `Response` is lazy — it does not serialize data until the response is returned through the middleware chain. If you modify `response.data` after creating the response, it affects what gets serialized.

## Drills

1. Open [openedx/core/djangoapps/enrollments/serializers.py](openedx/core/djangoapps/enrollments/serializers.py). Read `CourseEnrollmentSerializer`. For each field, determine: is it sourced from the model directly, or through a `source=` argument? Does any field access a related model?

2. In the same file, trace `get_course_modes` on `CourseSerializer`. What database query does it trigger per course? If you had 100 courses in a list response, how many times would this method be called? How would you fix the N+1 problem?

3. Open [openedx/core/djangoapps/enrollments/views.py](openedx/core/djangoapps/enrollments/views.py). Find `EnrollmentView.post`. Trace the full validation path: which serializer is used? What validations does it perform? What happens if `course_id` is missing from the request body?

4. Find a view in this codebase that uses `DeveloperErrorViewMixin`. Read the mixin. What does it add to the error response that a standard DRF view would not include?

5. Find a `SerializerMethodField` that makes a database query inside the method. Identify the N+1 risk. Write (as illustrative code) how the view would need to change to eliminate the extra queries.
