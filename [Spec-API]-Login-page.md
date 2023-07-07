# **Login page API**

### **Summary** : 

This is the API used to login

### **Endpoint** :

- POST: _/api/auth/login_

### **Request body** :

| params | type | required |
| --- | --- | --- |
| email | string | true |
| password | string | true |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number

        "data":{

                    token: string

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
- 500: If the server is down