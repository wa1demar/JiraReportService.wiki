##### 1. [List by ReportID](#list-by-reportid)
##### 2. [Add New Sprint](#add-new-sprint)
##### 3. [Update Sprint](#update-sprint)
##### 4. [Get Sprint](#add-sprint)
##### 5. [Delete Sprint](#delete-sprint)

### List by ReportID

* **Method:** GET
* **URL:** /v1/reports/{report_id}/sprints
* **Required in header:** 
* **Optional parameters:** 

Success response:
```json
{
  "sprints": [
    {
      "id": 1,
      "name": "name",
      "notCountTarget": false,
      "showUat": false,
      "state": "active",
      "type": 0,
      "endDate": 1458856800000,
      "startDate": 1458079200000,
      "reportId": 1
    }
  ]
}
```

### Add New Sprint

* **Method:** POST
* **URL:** /v1/reports/{report_id}/sprints
* **Required in header:** 
* **Optional parameters:** 

Request
```json
{
   "name": "new sprint",
   "notCountTarget": "true",
   "showUat": "false",
   "state": "active",
   "type": 0,
   "endDate": "2016-03-24T22:00:00.000Z",
   "startDate": "2016-03-15T22:00:00.000Z"
}
```

Success response:
```json
{
  "id": 3,
  "reportId": 1,
  "agileSprintId": null,
  "notCountTarget": true,
  "name": "new sprint",
  "state": "active",
  "type": 0,
  "startDate": 1458079200000,
  "endDate": 1458856800000,
  "completeDate": null,
  "showUat": false
}
```

### Update Sprint

* **Method:** PUT
* **URL:** /v1/reports/{report_id}/sprints/{sprint_id}
* **Required in header:** 
* **Optional parameters:** 

Request
```json
{
  "id": 1,
  "name": "sprint 1",
  "notCountTarget": false,
  "showUat": true,
  "state": "active",
  "type": 0,
  "endDate": 1458856800000,
  "startDate": 1458079200000,
  "reportId": 1
}
```

Success response:
```json
{
  "id": 1,
  "name": "sprint 1",
  "notCountTarget": false,
  "showUat": true,
  "state": "active",
  "type": 0,
  "endDate": 1458856800000,
  "startDate": 1458079200000,
  "reportId": 1
}
```

### Get Sprint

* **Method:** GET
* **URL:** /v1/reports/{report_id}/sprints/{sprint_id}
* **Required in header:** 
* **Optional parameters:** 

Success response:
```json
{
  "id": 1,
  "name": "sprint 2",
  "notCountTarget": false,
  "showUat": true,
  "state": "active",
  "type": 0,
  "endDate": 1458856800000,
  "startDate": 1458079200000,
  "reportId": 1
}
```

### Delete Sprint

* **Method:** DELETE
* **URL:** /v1/reports/{report_id}/sprints/{sprint_id}
* **Required in header:** 
* **Optional parameters:** 

