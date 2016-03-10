##### 1. [List reports](#list-reports)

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
