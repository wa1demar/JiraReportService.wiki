##### 1. [Jira Users List](#jira-users-list)

### Jira Users List

* **Method:** GET
* **URL:** /rest/v1/users
* **Required in header:** 
* **Optional parameters:** 

Success response:
```json
{
  "users": [
    {
      "fullName": "Alina Nor",
      "login": "anor",
      "jiraUserId": null
    },
    {
      "fullName": "Pavlo Ihnatolya",
      "login": "pignatolia",
      "jiraUserId": null
    },
    {
      "fullName": "Radim Beloborodov",
      "login": "rbeloborodov",
      "jiraUserId": null
    }  
  ]
}
```