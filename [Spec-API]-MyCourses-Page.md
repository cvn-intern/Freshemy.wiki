# **MyCourses Page API**

## **Search your own courses**

### **Summary** : 

This API is used to search your own courses

### **Endpoint** :

- GET: _/api/courses/search-my-courses?page_index={page\_index}&keyword={keyword}_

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

                        "thumbnail": string,

                        "ratings": number

                        "author": {
                        
                                "first_name":string,

                                "last_name":string,

                                "id": number
                        },

                        "categories":[

                                        {

                                            "id": number,

                                            "title": string,

                                        }

                        ],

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
| 200| Search My Course Successfully | Search My Course Successfully successfully, return data|
| 500| Internal Server | Server is down |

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
| 200| Course Deleted Successfully | Delete course successfully|
| 401| You don't have authorization | Unauthorized to delete course |
| 404| Course Not Found| Course data doesn't exist in the database |
| 500| Internal Server | Server is down |