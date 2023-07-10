# **Change Password API**

## **Change Password**

### **Summary** : 

This API will change user's password

### **Endpoint** :

- PATCH: _/api/users/change-password_

**Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```

### **Request body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| current\_password | string | true |
| new\_password | string | true |
| comfirm\_password | string | true |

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

- 200: If the request is successful.
- 400: If the request is failed.
- 401: If Unauthorized
- 500: If the server is down.