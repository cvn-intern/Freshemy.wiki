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

    "Authorization": "Bearer tokennnnnnnnn"

}
```
### **Request Body** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| title | string | true | title of course |
| slug | string | true | slug of course |
| status | boolean | true | status of course |
| description | string | true | description of course |
| summary | string | true | summary of course |
| categories | array\<int\> | true | list category of course |
| thumbnail | file | true | thumbnail file of course |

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
| 201| Create a new successful course | Create course successfully|
| 400| This slug is already in use | Course with the same slug exists |
| 400| Create a new failed course | Create course failed |
| 401| Unauthorized | Unauthorized to create course |
| 500| Internal server | Server is down |