The library will return the service document which is built from the data in the Entity Data Model if a GET request is issued to the service root (e.g. `http://myservice/odata`).

e.g.:

```json
{
    "@odata.context": "http://myservice/odata/$metadata",
    "value": [
        {
            "name": "Categories",
            "kind": "EntitySet",
            "url": "Categories"
        },
        {
            "name": "Products",
            "kind": "EntitySet",
            "url": "Products"
        }
    ]
}
```