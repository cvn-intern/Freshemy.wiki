# **Create Course Page API**

## **Create Course**

### **Summary** : 

This API will create a course

### **Endpoint** :

- POST: _/api/courses/_

### **Header :**
- headers:
```json
    {

        Authorization: "Bearer tokennnnnnnnn"

    }
```
### **Request Body** :

| **params** | **type** | **required** |
| --- | --- | --- |
| title | string | true |
| slug | string | true |
| status | boolean | true |
| description | string | true |
| summary | string | true |
| categories | array\<int\> | true |
| thumbnail | file | true |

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

### **Logout**

### **Summary** : 

This API will log out the user account

### **Endpoint** :

- POST: _/api/auth/logout_

**Request Body** :

- None

**Response** :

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

## **Get user information**

### **Summary** : 

This API will log out the user account

### **Endpoint** :

- GET: _/api/auth/me_

## **Header :**
- headers:
```json
{

Authorization: "Bearer tokennnnnnnnnn"

}
```
### **Request Body** :

- None

## **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status\_code": number,

        "data":{

                    url\_avatar: string,

                    first\_name: string,

                    last\_name: string,

                    email: string,

                    description: string

               }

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