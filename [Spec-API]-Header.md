# **Header API**

## **Search Courses**

### **Summary** : 

This API will search every course that suits the keyword

### **Endpoint** :

- GET: _/api/courses/search-result_

### **Request body** :

- None

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "statusCode": number

        "data":[

                {

                    thumbnail: string,

                    author: string,

                    rate: number,

                    category: string,

                    title: string,

                    id: number

                }

              ]

    }
```
- Failure:
```json
    {

        "success": false,

        "message": string,

        "statusCode": number

    }
```
### **Status code** :

- 200: If the request is successful.
- 400: If the request is failed.
- 500: If the server is down.