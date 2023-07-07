# **Signup page API**

### **Summary** : 

This is the API used to register user accounts

### **Endpoint** :

- POST: _/api/auth/signup_

**Request body** :

| params | type | required |
| --- | --- | --- |
| first\_name | string | true |
| last\_name | string | true |
| email | string | true |
| password | string | true |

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
- 400: If the request is failed
- 500: If the server is down