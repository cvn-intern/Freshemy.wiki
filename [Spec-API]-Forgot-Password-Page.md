# **Forgot Password API**

## **Forgot Password**

### **Summary** : 
- This is the API used to forgot password and the server will response a message in the mail you submit below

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
- 404: If the server can't find the email
- 500: If the server is down

## **Reset Password**

### **Summary** : This API is used to reset password when forgot password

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
- 404: If the server can't find the email
- 500: If the server is down