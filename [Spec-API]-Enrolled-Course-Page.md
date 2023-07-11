# **Enrolled Course Page API**

## **Search your enrolled courses**

### **Summary** : 

Search for the course you've signed up for

### **Endpoint** :

- GET: _/api/courses/search-enrolled?&pageIndex={page\_index}&keyword={keyword}_

### **Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Query** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| page\_index | number | true | page index to get data |
| keyword | string | false | keyword to search data |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number

        "data":{

                    "total_page": number,

                    "total_record": number,

                    "courses":[

                                {

                                    "id": number,

                                    "title": string,

                                    "summary": string,

                                    "rate": number

                                    "author": string

                                    "category": array

                                    "number_section": number,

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
- 401: If Unauthorized
- 500: If the server is down