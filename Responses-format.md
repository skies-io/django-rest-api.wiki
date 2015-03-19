## Success

To return a response to the client, your method must return a `django.http.HttpResponse`. To facilitate its use, a method `response` in the class `API` have been created. You can send your data object to this method , and the return HTTP code that you want:
```python
return self.response(data, code=201)
```

## Errors

For facilitate the error handling, you can raise an `rest_api.errors.ResponseError` whenever you need to return a response error.
Some custom ResponseError are already defined (`ResponseNotFound`, `ResponseForbidden`, ...). You could check out some examples in [project.py](https://github.com/skies-io/django-rest-api/blob/master/example/example/api_v1/project.py#L48-60).
