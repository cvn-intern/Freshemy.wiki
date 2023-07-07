# **MyCourses Page API**

## **Search your own courses**

### **Summary** : 

This API is used to search your own courses

### **Endpoint** :

- GET: _/api/courses/search-my-courses?pageIndex={page\_index}&keyword={keyword}_

### **Header :**

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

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

                        slug: string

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

## **Delete My Courses**

### **Summary** : 

This API will delete your course

### **Endpoint** :

- DELETE: _/api/courses/{id}_

### **Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Params** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number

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
- 401: If the request is failed
- 404: If the server can't find the courses
- 500: If the server is down