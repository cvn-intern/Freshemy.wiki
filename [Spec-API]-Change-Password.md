# **Change Password API**

## **Change Password**

### **Summary** : 

This API will change user's password

### **Endpoint** :

- PATCH: _/api/users/change-password_

**Header :**

- headers:
```json
{

    "Authorization": "Bearer tokennnnnnnnnn"

}
```

### **Request body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| current\_password | string | true | Current account password |
| new\_password | string | true | New password want to change |
| comfirm\_password | string | true | Confirm the new password you want to change |

### **Response** :

- Success:
```json
    {

        "success" : true,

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
| 200| Change password successfully | Change password successfully |
| 400| Bad request | Bad request |
| 400| Wrong password | Current password is wrong |
| 404| User is not found  | User doesn't exist in database |
| 401| Unauthorized | Invalid token |
| 500| Internal Server | Server is down |