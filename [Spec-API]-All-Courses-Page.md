# **All Courses Page API**

## **Select courses**

### **Summary** : 

This API will select and then filter, sort, and search based on the params passed in the request body

### **Endpoint** :

- POST: _/api/courses/paging_

### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| page\_index | number | true |
| keyword | string | false |
| categories | array\<int\> | false |
| sort\_by | string | false |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number

        "data":{

        "total\_page": number,

        "total\_record": number,

        "courses":[

                    {

                        "thumbnail": string,

                        "author":{

                                    "first_name": string,

                                    "last\_name": string,

                                    "id": number

                    },

                        "rate": number,

                        "categories":[

                                        {

                                                "id": number,

                                                "title": string

                                        }

                                    ],

                        "title": string,

                        "id": number,

                        "summary": string,

                        "status": boolean,

                        "attendees": number

                }

            ]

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
- 500: If the server is down