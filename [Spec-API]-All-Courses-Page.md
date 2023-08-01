# **All Courses Page API**

## **Select courses**

### **Summary** : 

This API will select and then filter, sort, and search based on the params passed in the request body

### **Endpoint** :

- GET: _/api/courses/get-all-courses?page_index={page_index}&keyword={keyword}&categories={categories1}&categories={categories2}&sort_by={sort_by}&rating={rating}_

### **Request Query** :

| **params** | **type** | **required** | **description** |
| --- | --- | --- | --- |
| page_index | number | true | page index to get data |
| keyword | string | false | keywords to search |
| category | int | false | category id to filter |
| sort_by | string | false | keywords to sort (newest, attendee) |
| rating | number | false | rating score to filter |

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

                                "thumbnail": string,

                                "author":{

                                    "first_name": string,

                                    "last_name": string,

                                    "id": number

                                },

                                "rate": number,

                                "categories":[

                                                {

                                                    "id": number,

                                                    "title": string

                                                }

                                             ],

                                "title": string,

                                "id": number,

                                "summary": string,

                                "status": boolean,

                                "attendees": number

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
| 200| Get data successfully | Get courses data successfully, return data|
| 400| Validation failed | Request body field missing|
| 500| Server down | Server is down |