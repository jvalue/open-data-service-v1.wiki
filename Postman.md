If you just want to give the ODS a try and feel like playing around with the API, take a look at [postman](https://www.getpostman.com/), which is an easy way to construct REST requests directly in your browser. You can find an up to date collection of API requests here:

https://www.getpostman.com/collections/25d694d4ba21348c5530

In order for this collection to work, postman needs to know a couple of things (e.g. passwords, urls, etc.), which can be set by importing a so called _environment_ file that looks like this:

```json
{
    "id": "b9d8ff70-9540-e7c6-e423-d8cd74d9c6e3",
    "name": "localhost",
    "values": [
        {
            "key": "ods_base_url",
            "value": "http://localhost:8080/ods/api/v1",
            "type": "text",
            "name": "ods_base_url",
            "enabled": true
        },
        {
            "key": "ods_admin_username",
            "value": "admin",
            "type": "text",
            "name": "ods_admin_username",
            "enabled": true
        },
        {
            "key": "ods_admin_password",
            "value": "admin",
            "type": "text",
            "name": "ods_admin_password",
            "enabled": true
        },
        {
            "key": "ceps_base_url",
            "value": "http://localhost:8082/ceps/api/v1",
            "type": "text",
            "name": "ceps_base_url",
            "enabled": true
        },
        {
            "key": "ceps_admin_password",
            "value": "admin",
            "type": "text",
            "name": "ceps_admin_password",
            "enabled": true
        },
        {
            "key": "ceps_admin_username",
            "value": "admin",
            "type": "text",
            "name": "ceps_admin_username",
            "enabled": true
        }
    ],  
    "timestamp": 1427127738012,
    "synced": false,
    "syncedFilename": ""
}
```
To import those variables, save the above JSON in a file and click the _environment_ button at the top of postman.