## Success

For return a response to the client, your method must by return a `django.http.HttpResponse`. To facilitate its use, a method `response` in the class `API` have been created. You can send to this method your object data, and the return HTTP code that you want:
```python
return self.response(data, code=201)
```

## Errors

For facilitate the handling errors, you can raise an `rest_api.errors.ResponseError` if you want return a response error.
Some custom ResponseError are already created (`ResponseNotFound`, `ResponseForbidden`, ...). We could see some examples in [project.py](https://github.com/skies-io/django-rest-api/blob/master/example/example/api_v1/project.py#L48-60).
