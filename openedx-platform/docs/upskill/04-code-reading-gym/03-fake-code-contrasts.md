# Fake Code Contrasts

## Coupling UI shape to DB shape

```python
# Illustrative fake code: not from this repo.
return Notification.objects.filter(user=request.user).values()
```

Better shape:

```python
# Illustrative fake code: not from this repo.
rows = Notification.objects.filter(user=request.user, web=True)
return NotificationSerializer(rows, many=True).data
```

Why here:

- Real repo uses serializer and filtered queryset in `notifications/views.py:77-95`.

## Missing permission filter

```python
# Illustrative fake code: not from this repo.
notification = Notification.objects.get(pk=request.data["notification_id"])
```

Better shape:

```python
# Illustrative fake code: not from this repo.
notification = get_object_or_404(Notification, pk=request.data["notification_id"], user=request.user)
```

Why here:

- Real repo uses the second pattern in `notifications/views.py:215-221`.

## Side effect in unreliable place

```python
# Illustrative fake code: not from this repo.
def get(self, request):
    tracker.emit("event", payload)
    return Response(data)
```

Better shape:

```python
# Illustrative fake code: not from this repo.
def get(self, request):
    enqueue_analytics(payload)
    return Response(data)
```

Why here:

- Real repo defers progress analytics to Celery in `course_home_api/tasks.py:22-62`.

## Swallowing errors without scope

```python
# Illustrative fake code: not from this repo.
except Exception:
    return Response({})
```

Better shape:

```python
# Illustrative fake code: not from this repo.
except KeyError:
    return Response(status=400)
```

Why here:

- Zendesk proxy distinguishes `AttributeError` and `KeyError` in `v1/views.py:75-80`.

## Overusing unsafe casts / assumptions

```python
# Illustrative fake code: not from this repo.
student_id = int(request.GET["student_id"])
```

Better shape:

```python
# Illustrative fake code: not from this repo.
try:
    student_id = int(raw_student_id)
except ValueError as exc:
    raise Http404 from exc
```

Why here:

- Real repo uses the safer pattern in `progress/views.py:158-163`.

## N+1-ish aggregation smell

```python
# Illustrative fake code: not from this repo.
for enrollment in enrollments:
    mode_info[enrollment.course_id] = fetch_mode(enrollment.course_id)
```

Better shape:

```python
# Illustrative fake code: not from this repo.
ids = [en.course_id for en in enrollments]
all_modes = load_modes(ids)
```

Why here:

- Learner home preloads modes in `learner_home/views.py:103-123`.

## Casual public contract change

```python
# Illustrative fake code: not from this repo.
response["count"] = str(count)
```

Better shape:

```python
# Illustrative fake code: not from this repo.
response["count"] = count
```

Why here:

- Notification count shape is part of a real API contract in `notifications/views.py:111-149`.

## Trusting user identity from payload

```python
# Illustrative fake code: not from this repo.
email = request.data["requester"]["email"]
```

Better shape:

```python
# Illustrative fake code: not from this repo.
email = request.user.email
```

Why here:

- Real repo uses server-trusted identity in `zendesk_proxy/v1/views.py:67-74`.
