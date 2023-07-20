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
| 400| Email or password is invalid | Invalid email or password|
| 400| Email sending failed, please login to the account you just registered to be sent confirmation email again | Unverified account will be sent a verification link to the email, but the sending process is failed |
| 400| Unverified account, We have sent you a verification link, please check your email soon before it expires!| Successfully sent a verification link to email|
| 500| Internal Server | Server is down |
