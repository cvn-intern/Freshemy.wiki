# **Profile Author Page API**

### **Summary** : 

This API will select the basic information of the author (their course list) or the user

### **Endpoint** :

- GET: _/api/users/{id}_

### **Request Param** :

| Params | Type | Required | Description |
| --- | --- | --- | --- |
| id | number | true | User identifier |

**Response** :

- Success:
```json
{

    "success": true,

    "message": "string",

    "status_code": number,

    "data":{

                "first_name": string,
                "last_name": string,
                "url_avatar": string,
                "description": string,
                "courses":[

                            {

                                "id": number,

                                "title": string,

                                "summary": string,

                                "rate": number

                                "author": string

                                "category": array

                                "number_section": number,

                                "slug": string,

                                "courses_categories": [
                                
                                       {
                                        
                                        "id": number,
                                          
                                        "course_id": number,

                                        "category_id": number,
                                        
                                        "category": {
 
                                              "id": number,

                                              "title": string

                                           }

                                       }

                                 ]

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
| 200| Get profile successfully | Get profile successfully, return data |
| 400| Validation failed | Request body field missing |
| 404| Can't find user data | The server cannot find the requested resource|
| 500| Server down | Server is down |
