##### 1. [List by Sprint](#list-by-sprint)

### List by Sprint

* **Method:** GET
* **URL:** /v1/sprints/{sprint_id}/developers
* **Required in header:** 
* **Optional parameters:** 

Success response:
```json
{
  "developers": [
    {
      "id": 1,
      "developerLogin": null,
      "developerName": null,
      "engineerLevel": 1,
      "participationLevel": 1,
      "daysInSprint": 10,
      "defectHours": null,
      "defectMax": null,
      "defectMin": null,
      "targetHours": null,
      "targetPoints": 0,
      "uatDefectHours": null,
      "uatDefectMax": null,
      "uatDefectMin": null
    }
  ]
}
```