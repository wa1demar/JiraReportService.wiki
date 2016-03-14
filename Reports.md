##### 1. [List reports](#list-reports)
##### 2. [Add report](#add-report)
##### 3. [Get report](#get-report)
##### 4. [Update report](#update-report)
##### 5. [Delete report](#delete-report)

### List reports

**Fetch list of all reports**

* **Method:** GET
* **URL:** /rest/v1/reports
* **Required in header:** 
* **Optional parameters:** 

Success response:
```json
{
  "reports": [
    {
      "id": 1,
      "title": "test report",
      "creator": "Creator",
      "creatorId": 1,
      "boardId": 1,
      "boardName": null,
      "createdDate": 1457620718676,
      "updatedDate": 1457620720113,
      "closedDate": null,
      "typeId": null,
      "closed": false,
      "admins": [
        {
          "id": 1,
          "login": "Demo Admin",
          "fullName": "Demo Admin"
        },
        {
          "id": 2,
          "login": "admin",
          "fullName": "Anower Admin"
        }
      ]
    }
  ]
}
```

### Add report

**Add new report**

* **Method:** POST
* **URL:** /rest/v1/reports
* **Required in header:** 
* **Optional parameters:** 

Request
```json
{
  "admins": ["vbalazh", "mkoshelya"],
  "boardId": 2,
  "creator": "admin",
  "title": "Test",
  "typeId": 1
}

```

Success response:
```json
{
  "id": 8,
  "title": "Test",
  "creator": "admin",
  "creatorId": null,
  "boardId": 2,
  "boardName": null,
  "createdDate": null,
  "updatedDate": null,
  "closedDate": null,
  "typeId": null,
  "closed": false,
  "admins": [
    {
      "fullName": "Vasyl Balazh",
      "login": "vbalazh",
      "jiraUserId": null
    },
    {
      "fullName": "Maksim Koshelya",
      "login": "mkoshelya",
      "jiraUserId": null
    }
  ]
}
```

### Get report

* **Method:** GET
* **URL:** /rest/v1/reports/{id}
* **Required in header:** 
* **Optional parameters:** 

Success response:
```json
{
  "id": 8,
  "title": "Test",
  "creator": "admin",
  "creatorId": null,
  "boardId": 2,
  "boardName": null,
  "createdDate": null,
  "updatedDate": null,
  "closedDate": null,
  "typeId": null,
  "closed": false,
  "admins": [
    {
      "fullName": "Vasyl Balazh",
      "login": "vbalazh",
      "jiraUserId": null
    },
    {
      "fullName": "Maksim Koshelya",
      "login": "mkoshelya",
      "jiraUserId": null
    }
  ]
}
```

### Update report

* **Method:** PUT
* **URL:** /rest/v1/reports/{id}
* **Required in header:** 
* **Optional parameters:** 

Request
```json
{
  "id": 12,
  "title": "Qwerty",
  "creator": "admin",
  "boardId": 3,
  "boardName": "test",
  "createdDate": "2016-02-12",
  "updatedDate": null,
  "closedDate": "2016-02-12",
  "typeId": 1,
  "closed": false,
  "admins": ["Kvovk"]
}

```

Success response:
```json
{
  "id": 12,
  "title": "Qwerty",
  "creator": "admin",
  "boardId": 3,
  "boardName": null,
  "createdDate": null,
  "updatedDate": null,
  "closedDate": null,
  "typeId": 1,
  "closed": false,
  "admins": [
    {
      "fullName": "Kate Vovk",
      "login": "Kvovk",
      "jiraUserId": null
    }
  ]
}
```

### Delete report

* **Method:** DELETE
* **URL:** /rest/v1/reports/{id}
* **Required in header:** 
* **Optional parameters:** 

