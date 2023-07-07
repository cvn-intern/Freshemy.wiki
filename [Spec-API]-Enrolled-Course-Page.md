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

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Query** :

| **params** | **type** | **required** |
| --- | --- | --- |
| page\_index | number | true |
| keyword | string | false |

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

                    courses:[

                                {

                                    id: number,

                                    title: string,

                                    summary: string,

                                    rate: number

                                    author: string

                                    category: array

                                    number\_section: number,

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
- 404: If Unauthorized
- 500: If the server is down