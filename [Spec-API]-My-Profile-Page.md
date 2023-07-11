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

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| avatar | file | true | avatar file |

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

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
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

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| last\_name | string | true | User's last name |
| first\_name | string | true | User's first name |
| description | string | true | User's description |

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

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
- 500: If the server is down

## **Logout**

### **Summary** : 

This API will log out the user account

### **Endpoint** :

- POST: /api/auth/logout

### **Request Body** :

- None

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

- 200: If the request is successful
- 400: If the request is failed
- 500: If the server is down

## **Get user information**

### **Summary** : 

This API will log out the user account

### **Endpoint** :

- GET: /api/auth/me

### **Header** 👍
- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Body** :

- None

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number,

        “data”:{
		 "url_avatar": string,
		 "first_name": string,
		 "last_name": string,
		 "email": string,
		 "description": string
               }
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

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
- 500: If the server is down