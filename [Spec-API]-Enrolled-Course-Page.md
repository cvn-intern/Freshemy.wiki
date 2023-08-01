# **Enrolled Course Page API**

## **Search your enrolled courses**

### **Summary** : 

Search for the course you've signed up for

### **Endpoint** :

- GET: _/api/courses/search-enrolled?&pageIndex={page\_index}&keyword={keyword}_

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
                                "thumbnail": string,

                                "id": number,

                                "title": string,

                                "summary": string,

                                "author": {

                                            "first_name":string,

                                            "last_name":string,

                                            "id":number

                                }

                                "ratings": number,

                                "categories":[

                                        {

                                            "id": number,

                                            "title": string,

                                        }
                                ],

                                "number_section": number,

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
| 200| Get data successfully | Get subscribed courses data successfully, return data|
| 400| Validation failed | Request body field missing|
| 401| Unauthorized | Unauthorized to get subscribed courses data|
| 500| Server down | Server is down |