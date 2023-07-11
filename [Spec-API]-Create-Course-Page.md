# **Create Course Page API**

## **Create Course**

### **Summary** : 

This API will create a course

### **Endpoint** :

- POST: _/api/courses/_

### **Header :**
- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnn"

    }
```
### **Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| title | string | true | title of course |
| slug | string | true | slug of course |
| status | boolean | true | status of course |
| description | string | true | description of course |
| summary | string | true | summary of course |
| categories | array\<int\> | true | list category of course |
| thumbnail | file | true | thumbnail file of course |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number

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

- 201: If successfully created
- 400: If the request is failed
- 401: If Unauthorized
- 500: If the server is down