##### 1. [Jira Boards List](#jira-boards-list)

### Jira Boards List

* **Method:** GET
* **URL:** /rest/v1/boards
* **Required in header:** 
* **Optional parameters:** 

Success response:
```json
{
  "boards": [
    {
      "id": 1,
      "boardId": 12,
      "name": "RWS Website Creator Project",
      "type": "scrum",
      "projectKey": "RWCP",
      "projectJiraId": 12500
    },
    {
      "id": 2,
      "boardId": 13,
      "name": "DataSwell+Phocuswright",
      "type": "scrum",
      "projectKey": "DAT",
      "projectJiraId": 10401
    }
  ]
}
```