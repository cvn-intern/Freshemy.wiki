# **HomePage API**

## **Search My Courses**

### **Summary** : 

This API will select the top 10 most registered courses

### **Endpoint** :

- GET: _/api/courses/top-10_

### **Request body** :

- None

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": String,

        "status_code": number

        "data":[

                    {

                        "thumbnail": string,

                        "author": string,

                        "rate": number,

                        "categories":[

                                        {

                                            "id": number,

                                            "title": string,

                                        }

                                   ],

                        "title": string,

                        "id": number,
                        
                        "slug": string

                    }

              ]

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

## **Get all categories**

### **Summary** : 

This API will select all the categories

### **Endpoint** :

- GET: _/api/categories/get-all_

### **Request body** :

- None

### **Response** :

- Success:
```json
    {

        "success" : true,

        "message": string,

        "status_code": number

        "data":[

                    {

                        "title": string,

                        "id": number

                    }

              ]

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