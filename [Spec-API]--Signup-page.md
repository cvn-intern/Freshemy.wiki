# **Signup page API**

### **Summary** : 

Register new account 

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
| 200| Sign up successfully | Sign up successfully |
| 400| Validation failed | Request body field missing|
| 500| Server down | Server is down |