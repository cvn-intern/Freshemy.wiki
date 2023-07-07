# **Profile Author Page API**

### **Summary** : 

This API will select the basic information of the author (their course list) or the user

### **Endpoint** :

- GET: _/api/users/{id}_

### **Request Param** :

| params | type | required |
| --- | --- | --- |
| id | number | true |

**Response** :

- Success:
```json
    {

        "success" : true,

        "message": "string",

        "status\_code": number,

        "data":{

                    first\_name: string,
                    last\_name: string,
                    url\_avatar: string,
                    description: string,
                      courses:[

                                {

                                    id: number,

                                    title: string,

                                    summary: string,

                                    rate: number

                                    author: string

                                    category: array

                                    number\_section: number,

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

        "status\_code": number

    }
```
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 404: If the server can't find the email
- 500: If the server is down