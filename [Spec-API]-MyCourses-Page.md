# **MyCourses Page API**

## **Search your own courses**

### **Summary** : 

This API is used to search your own courses

### **Endpoint** :

- GET: _/api/courses/search-my-courses?pageIndex={page\_index}&keyword={keyword}_

### **Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Query** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| page\_index | number | true | page index to get data |
| keyword | string | false | keyword to search data |

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number

        "data":{

        "total_page": number,

        "total_record": number,

        "courses":[

                    {

                        "id": number,

                        "title": string,

                        "summary": string,

                        "rate": number

                        "author": string

                        "category": array

                        "number_section": number,

                        "slug": string

                    }

               ]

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
| 200| Get data successfully | Get the list of courses data successfully, return data|
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to get data |
| 500| Server down | Server is down |

## **Delete My Courses**

### **Summary** : 

This API will delete your course

### **Endpoint** :

- DELETE: _/api/courses/{id}_

### **Header :**

- headers:
```json
    {

        "Authorization": "Bearer tokennnnnnnnnn"

    }
```
### **Request Params** :

| **Params** | **Type** | **Required** | **Description** |
| --- | --- | --- | --- |
| id | number | true | course identifier |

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
| 200| Delete successfully | Delete course successfully|
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to delete course |
| 404| Can't find resource| Course data doesn't exist in the database |
| 500| Server down | Server is down |