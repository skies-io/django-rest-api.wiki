## Pagination

The results of type *list* can sometimes have a lot of data. Therefore it is necessary to cut the data in multiple page.

You can specify 2 parameters for manage the pagination of a response:
* **page:** the current page (default 1)
* **limit:** the limit of elements per page (default 25)

```shell
$> curl -X GET http://127.0.0.1:8000/api/1.0/project?limit=3
{
    "count_results": 3,
    "current_page": 1,
    "format": {
        "id": "id",
        "name": "name",
        "owner": {
            "email": "owner__email",
            "id": "owner__id"
        }
    },
    "limit": 3,
    "number_pages": 2,
    "results": [
        {
            "id": 1,
            "name": "Skies",
            "owner": {
                "email": "aurelien.maigret@skies.io",
                "id": 2
            }
        },
        {
            "id": 2,
            "name": "ComeOn",
            "owner": {
                "email": "dewep.net@gmail.com",
                "id": 1
            }
        },
        {
            "id": 3,
            "name": "IE-Android",
            "owner": {
                "email": "henry@toto.fr",
                "id": 3
            }
        }
    ],
    "total_results": 4
}
```
```shell
$> curl -X GET "http://127.0.0.1:8000/api/1.0/project?limit=3&page=2"
{
    "count_results": 1,
    "current_page": 2,
    "format": {
        "id": "id",
        "name": "name",
        "owner": {
            "email": "owner__email",
            "id": "owner__id"
        }
    },
    "limit": 3,
    "number_pages": 2,
    "results": [
        {
            "id": 4,
            "name": "ProjectEIP",
            "owner": {
                "email": "pierre@toto.fr",
                "id": 4
            }
        }
    ],
    "total_results": 4
}
```

## Order

You can also sort the results through a field:

* **order:** The name of the field
* **sort:** The orientation of the sort (*asc* or *desc*, default *asc*)

Example:
```shell
$> curl -X GET "http://127.0.0.1:8000/api/1.0/project?limit=3&order=id&sort=desc"
...
```

## Filter

At last, you could filter the results in function a field. You must sent the field that you want filter by the parameter `field`, and filter this with at least one of the follow commands:

* **exact**
* **iexact**
* **contains**
* **icontains**
* **gt**
* **gte**
* **lt**
* **lte**
* **startswith**
* **istartswith**
* **endswith**
* **iendswith**
* **isnull**
* **regex**
* **iregex**

You could try the comportement of each of them in the [Django documentation](https://django-chinese-docs-14.readthedocs.org/en/latest/ref/models/querysets.html#field-lookups).

```shell
$> curl -X GET "http://127.0.0.1:8000/api/1.0/project?filter=owner__id&gte=2&lt=4"
{
    "count_results": 2,
    "current_page": 1,
    "format": {
        "id": "id",
        "name": "name",
        "owner": {
            "email": "owner__email",
            "id": "owner__id"
        }
    },
    "limit": 25,
    "number_pages": 1,
    "results": [
        {
            "id": 1,
            "name": "Skies",
            "owner": {
                "email": "aurelien.maigret@skies.io",
                "id": 2
            }
        },
        {
            "id": 3,
            "name": "IE-Android",
            "owner": {
                "email": "henry@toto.fr",
                "id": 3
            }
        }
    ],
    "total_results": 2
}
```