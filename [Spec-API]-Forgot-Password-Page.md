# **Forgot Password API**

## **Forgot Password**

### **Summary** : 
- Request reset password using Gmail when forgot

### **Endpoint** :

- POST: _/api/auth/forgot-password_

### **Request body** :

| Params | Type | Required | Description |
| --- | --- | --- | --- |
| email | string | true | User's email to retrieve password |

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
| 200| Sent a verification code to your email | A reset password link is sent to the user's email |
| 400| Bad request | Bad request |
| 404| Email does not exist | Input email doesn't exist in the database|
| 500| Internal Server | Server is down |

## **Reset Password**

### **Summary**: Reset password 

### **Endpoint** :

- POST: _/api/auth/reset-password_

### **Request body** :

| Params | Type | Required | Description |
| --- | --- | --- | --- |
| new\_password | string | true | New password for account is being retrieved |
| comfirm\_password | string | true | Confirm password again | 
| key\_verify | string | true | Verification key to recover password |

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
| 200| Request successfully | Reset password successfully |
| 400| Validation fail | Request body field missing|
| 404| You don't have authorization | Unauthorized to change password |
| 500| Internal Server | Server is down |

