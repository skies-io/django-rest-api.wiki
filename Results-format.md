## Format response

### Standard response

For simplify the formatting of the results, you can defined an object generic for your API class, which will be used for automatically formatting the results of your model. This object (called `format_object`) contains the list of fields that you want returned. You could specify the field of your model to used in a sub-object, with the key `field`. If this key not exist, the key of the sub-object is used like field. Example:
```python
from rest_api.API import API
from rest_api.errors import ResponseNotFound
from example.models import Project

class ProjectAPI(API):
    format_object = {
        "id": {},
        "name": {},
        "owner": {"field": "owner__email"}
    }

    # GET /api/1.0/project/<id>
    def method_get_detail(self, session, request, _id, **kwargs):
        try:
            project = Project.objects.get(pk=_id)
        except:
            raise ResponseNotFound(details=["Project not found"])
        return self.response(self.format(project))
```
```shell
$> curl -X GET http://127.0.0.1:8000/api/1.0/project/1
{
    "id": 1,
    "name": "Skies",
    "owner": "aurelien.maigret@skies.io"
}
```

This method works also for the results of type *list*. Moreover, you can specify if you don't want a specific field in this type (with the parameter `list` to `False` in the sub-object). It will be so only seen in the type *detail*. Example:
```python
from rest_api.API import API
from rest_api.errors import ResponseNotFound
from example.models import Project

class ProjectAPI(API):
    format_object = {
        "id": {},
        "name": {},
        "owner": {"field": "owner__email", "list": False}
    }

    # GET /api/1.0/project/<id>
    def method_get_detail(self, session, request, _id, **kwargs):
        try:
            project = Project.objects.get(pk=_id)
        except:
            raise ResponseNotFound(details=["Project not found"])
        return self.response(self.format(project))
```
```shell
$> curl -X GET http://127.0.0.1:8000/api/1.0/project
{
    "count_results": 2,
    "current_page": 1,
    "format": {
        "id": "id",
        "name": "name"
    },
    "limit": 25,
    "number_pages": 1,
    "results": [
        {
            "id": 1,
            "name": "Skies"
        },
        {
            "id": 2,
            "name": "ComeOn"
    ],
    "total_results": 2
}
```
```shell
$> curl -X GET http://127.0.0.1:8000/api/1.0/project/1
{
    "id": 1,
    "name": "Skies",
    "owner": "aurelien.maigret@skies.io"
}
```

The type *list* is automatically set when you called the method `pagination` (we will see after its use). If you don't called this method, you can force this type:
```python
self.is_list = True
self.format(item)
```

By default, the method `format` choice the format object `self.format_object`. But you can specify an other format (for your custom route for example):
```python
self.format(item, _format=self.format_object_contributors)
```
You could also find an example in [project.py](https://github.com/skies-io/django-rest-api/blob/master/example/example/api_v1/project.py#L87-101).

### Sub-object

The sub-objects could be more complex. You can for example create really a sub-object in the result, in the key `object`:
```python
format_object = {
    "id": {},
    "name": {},
    "owner": {
        "object": {
            "id": {"field": "owner__id"},
            "email": {"field": "owner__email"}
        }
    }
}
```
```shell
$> curl -X GET http://127.0.0.1:8000/api/1.0/project/1
{
    "id": 1,
    "name": "Skies",
    "owner": {
        "id": 2,
        "email": "aurelien.maigret@skies.io"
    }
}
```

Or it may happen that one of the fields is a `ManyToManyField`, so an array of sub-results. In this case, you don't have specify the field name in the key `field`, but in the key `object_list`:
```python
format_object = {
    "id": {},
    "name": {},
    "owner": {
        "object": {
            "id": {"field": "owner__id"},
            "email": {"field": "owner__email"}
        }
    },
    "contributors": {
        "list": False,
        "object_list": "contributors",
        "object_list_order": "id",
        "object": {
            "id": {"field": "id"},
            "email": {"field": "email"}
        }
    }
}
```
```shell
$> curl -X GET http://127.0.0.1:8000/api/1.0/project/2
{
    "contributors": [
        {
            "email": "aurelien.maigret@skies.io",
            "id": 2
        },
        {
            "email": "henry@toto.fr",
            "id": 3
        }
    ],
    "id": 2,
    "name": "ComeOn",
    "owner": {
        "email": "dewep.net@gmail.com",
        "id": 1
    }
}
```

## Custom results

### Pagination

* pagination
* page/limit
* example

### Order

* Order results by field
* Sort asc/desc
* example

### Filter

* Field filter
* List filters
* Multiple filters
* Example