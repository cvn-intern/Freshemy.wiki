# **My Profile Page API**

## **Edit user avatar**

### **Summary** : 

This api will change the user's avatar

### **Endpoint** :

- PATCH: _/api/users/change-avatar_

**Header :**

- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| avatar | file | true |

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
- 500: If the server is down

## **Edit user information**

### **Summary** : 

This api will change the user's information

### **Endpoint** :

- PUT: _/api/users/change-information_

### **Header :**
- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| last\_name | string | true |
| first\_name | string | true |
| description | string | true |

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
- 500: If the server is down