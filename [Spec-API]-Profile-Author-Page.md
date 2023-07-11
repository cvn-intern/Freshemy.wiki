# **Profile Author Page API**

### **Summary** : 

This API will select the basic information of the author (their course list) or the user

### **Endpoint** :

- GET: _/api/users/{id}_

### **Request Param** :

| Params | Type | Required | Description |
| --- | --- | --- | --- |
| id | number | true | User identifier |

**Response** :

- Success:
```json
    {

        "success" : true,

        "message": "string",

        "status_code": number,

        "data":{

                    "first_name": string,
                    "last_name": string,
                    "url_avatar": string,
                    "description": string,
                    "courses":[

                                {

                                    "id": number,

                                    "title": string,

                                    "summary": string,

                                    "rate": number

                                    "author": string

                                    "category": array

                                    "number_section": number,

                                    "slug": string

                                }

                           ]

               }

    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "status_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 404: If the server cannot find the requested resource
- 500: If the server is down