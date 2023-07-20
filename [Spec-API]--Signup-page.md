# **Signup page API**

### **Summary** : 

Register new account 

### **Endpoint** :

- POST: _/api/auth/signup_

**Request body** :

| Params | Type | Required | Description |
| --- | --- | --- | --- |
| first\_name | string | true | User's first name |
| last\_name | string | true | User's last name |
| email | string | true | User's email |
| password | string | true | User's password |
| confirm_password| string | true | Confirm user's password |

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
| 200| Signup successfully, please check your email | Sign up successfully, the mail is sent to user's email to verify the account |
| 400| Validation failed | Request body field missing|
| 400| Email sending failed, please login to the account you just registered to be sent confirmation email again | Failed to send verification mail to user email |
| 400| Email already exists| Email already exists|
| 400| Signup failed | Signup failed|
| 500| Internal Server | Server is down |