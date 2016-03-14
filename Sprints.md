##### 1. [List by ReportID](#list-by-reportid)
##### 2. [Add New Sprint](#add-new-sprint)
##### 3. [Delete Sprint](#delete-sprint)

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
      "reportId": 1,
      "agileSprintId": 2,
      "notCountTarget": 2,
      "name": "test",
      "state": null,
      "type": 1,
      "startDate": 1457716541094,
      "endDate": 1457716542531,
      "completeDate": 1457716544830,
      "showUat": 1
    }
  ]
}
```

### Add New Sprint

* **Method:** Post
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

### Delete Sprint

* **Method:** DELETE
* **URL:** /v1/reports/{report_id}/sprints/{id}
* **Required in header:** 
* **Optional parameters:** 

