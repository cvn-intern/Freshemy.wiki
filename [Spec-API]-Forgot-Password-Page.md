# **Forgot Password API**

## **Forgot Password**

### **Summary** : 
- Request reset password using Gmail when forgot

### **Endpoint** :

- POST: _/api/auth/forgot-password_

### **Request body** :

| params | type | required |
| --- | --- | --- |
| email | string | true |

### **Response** :

- Success:
```json
{
    "success": true,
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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Request successfully | Login successfully, return data |
| 400| Validation fail | Request body field missing|
| 404| Invalid email | The email doesn't exist in the database |
| 500| Server down | Server is down |

## **Reset Password**

### **Summary**: Reset password 

### **Endpoint** :

- POST: _/api/auth/reset-password_

### **Request body** :

| params | type | required |
| --- | --- | --- |
| new\_password | string | true |
| comfirm\_password | string | true |
| key\_verify | string | true |
| email | string | true |

### **Response** :

- Success:
```json
{
    "success": true,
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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Request successfully | Login successfully, return data |
| 400| Validation fail | Request body field missing|
| 404| Invalid email | The email doesn't exist in the database |
| 500| Server down | Server is down |
