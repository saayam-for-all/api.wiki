# Saayam REST-API Documentation

# API List
**Status**: Implementation Complete(✅) **|** Implementation In Progress(☑️)
| Status | API | METHOD | Backend-Service (Owner/Contact) | User-Group Access | Client Feature | Short Description | Assignor (web-app + mobile-app) | Assignee |
| :---: | --- | :---: | :---: | :---: | :---: | --- |:---: | :---: |
| ☑️ | [/volunteer-promotion-wizard/skills](#/volunteer-promotion-wizard/skills) | GET | Volunteers () | ALL | Volunteer Promotion Wizard (Step-3) | To get the total list of available skills | Sai Revanth Tummala + * | Sai Revanth Tummala | 
| ☑️ | [/volunteer-promotion-wizard/skills](#/volunteer-promotion-wizard/skills) | POST | Volunteers () | ALL | Volunteer Promotion Wizard (Step-3) | To update the skills list selected by a user | Sai Revanth Tummala + * | Sai Revanth Tummala |
| ☑️ | [/volunteer-promotion-wizard/availability](#/volunteer-promotion-wizard/availability) | GET | Volunteers () | ALL | Volunteer Promotion Wizard (Step-4) | To get the calamity check-box status and availability time windows already selected by the user | Sai Revanth Tummala + * | Sai Revanth Tummala |
| ☑️ | [/volunteer-promotion-wizard/availability](#/volunteer-promotion-wizard/availability) | POST | Volunteers () | ALL | Volunteer Promotion Wizard (Step-4) | To update the calamity check-box status and availability time windows of a user | Sai Revanth Tummala + * | Sai Revanth Tummala |

# Need Clarification
- **Volunteer Promotion Wizard:** Is single api(GET & POST) sufficient for all steps ?

Feature|Web-app|Mobile-app
--|--|--
step -1 | Rajesh | Prakhar Seth/Parth Barot
step -2 | Vamsi | Prakhar Seth/Parth Barot
step -3 | Sai Revanth | Prakhar Seth/Parth Barot
step -4 | Sai Revanth | Prakhar Seth/Parth Barot

- **Profile Section:**
  * Do we need api for notification toggle button - allow/deny notifications ?
  * Api may not be necessary for email/password/... change
  * Do we need separate api calls for tabs(Your Profile, Personal Information, Organization Details) ?

Feature |Web-app|Mobile-app
--|--|--
user info(GET & POST) | Deepika/Deekshita | Ashan Deen
Picture (GET & POST) | Deepika/Deekshita | Ashan Deen

- **Dashboard**
  * Different GET api calls are required for these tabs(My Request, Other Requests, Managed Request(for volunteers-role only)) ?

Feature |Web-app|Mobile-app
--|--|--
Description (GET&POST) | Gaurav/Deekshita| Rashmi
Comments (GET&POST) | Gaurav/Deekshita | Rashmi

- **Create Help Request**

Feature |Web-app|Mobile-app
--|--|--
POST | Gaurav/Mounika| Prakhar Seth

- **Notifications**

Feature |Web-app|Mobile-app
--|--|--
GET | Bhavesh | Parth Barot


# API Documentation

## /volunteer-promotion-wizard/skills <a id='/volunteer-promotion-wizard/skills'></a>
### GET
* **Response**: Json object containing all the available skills list
* **Description**: Returns the json object received from volunteer micro-service
### POST
* **Request**: Json object which has the user selected skills
* **Description**: Calls volunteer micro-service with the received json object

## /volunteer-promotion-wizard/availability <a id='/volunteer-promotion-wizard/availability'></a>
### GET
* **Response**: Json object containing all the availability time windows and calamity check-box status of a user
* **Description**: Returns the json object received from volunteer micro-service
### POST
* **Request**: Json object containing all the availability time windows and calamity check-box status of a user
* **Description**: Calls volunteer micro-service with the received json object
