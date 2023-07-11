# **Login page API**

### **Summary** : 

Login with email and password

### **Endpoint** :

- POST: _/api/auth/login_

### **Request body** :

| Params | Type | Required | Description |
| --- | --- | --- | --- |
| email | string | true | email of user account |
| password | string | true | account password |

### **Response** :

- Success:
```json
{
    "success": true,
    "message": string,
    "status_code": number
    "data": {
        "token": string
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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Logged in successfully | Login successfully, return data |
| 400| Invalid user | Invalid email or password|
| 500| Server down | Server is down |
