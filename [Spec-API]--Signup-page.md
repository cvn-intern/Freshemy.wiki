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
| 201| Sign up successfully | Sign up successfully |
| 400| Validation failed | Request body field missing|
| 400| Email already exists| Email already exists|
| 400| Email already exists| Signup failed|
| 500| Server down | Server is down |