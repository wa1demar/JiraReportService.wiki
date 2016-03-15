##### 1. [Jira Sprints List](#jira-sprints-list)

### Jira Sprints List

* **Method:** GET
* **URL:** /rest/v1/boards/{board_id}/sprints
* **Required in header:** 
* **Optional parameters:** 

Success response:
```json
{
  "sprints": [
    {
      "id": 204,
      "name": "Sprint 1",
      "state": "closed",
      "startDate": 1404909285930,
      "endDate": 1406118840000,
      "completeDate": 1407339884827
    },
    {
      "id": 205,
      "name": "Sprint 2",
      "state": "closed",
      "startDate": 1407339904980,
      "endDate": 1408286400000,
      "completeDate": 1408373222310
    }
  ]
}
```