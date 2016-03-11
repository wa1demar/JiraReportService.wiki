##### 1. [List by ReportID](#list-by-reportid)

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