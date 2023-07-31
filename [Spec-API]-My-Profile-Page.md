# **My Profile Page API**

## **Post thumbnail to cloudinary**

### **Summary** : 

This API will upload image to cloudinary

### **Endpoint** :

- POST: _/api/filestorage/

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
| upload_preset | string | true | preset of cloudinary |
| thumbnail | file(max: 4MB) | true | course thumbnail file |

### **Response** :

- Success:
```json
    {

        "success": true,

        "message": string,

        "status_code": number,

        "data": {

                "public_id":string,

                "width": number,

                "height": number,

                "url": string,

                "secure_url": string                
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
| Status code | Message | Description|
| --- | --- | --- |
| 201| Upload image successfully | Upload image successfully |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to upload the thumbnail of course |
| 500| Server down | Server is down |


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
| thumbnail | string | true | url of image |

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
| 200| Change avatar successfully | Change avatar successfully |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to change avatar |
| 500| Server down | Server is down |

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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Update profile successfully | Update profile successfully |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to update profile |
| 500| Server down | Server is down |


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
| Status code | Message | Description|
| --- | --- | --- |
| 200| Log out successfully | Log out successfully |
| 400| Can't logout | Can't logout |
| 500| Server down | Server is down |

## **Get user information**

### **Summary** : 

This API will get user information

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
| 200| Get profile successfully | Get profile successfully |
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to get profile |
| 500| Server down | Server is down |