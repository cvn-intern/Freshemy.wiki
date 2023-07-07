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

| **params** | **type** | **required** |
| --- | --- | --- |
| title | string | true |
| slug | string | true |
| status | boolean | true |
| description | string | true |
| summary | string | true |
| categories | array\<int\> | true |
| thumbnail | file | true |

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

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
- 500: If the server is down