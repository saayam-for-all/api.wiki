# Saayam REST-API Documentation

# API List
**Status**: Implementation Complete(✅) **|** Implementation In Progress(☑️)
| Status | API | METHOD | Backend-Service (Owner/Contact) | User-Group Access | Client Feature | Short Description | Assignor (web-app + mobile-app) | Assignee |
| :---: | --- | :---: | :---: | :---: | :---: | --- |:---: | :---: |
|  | [/volunteer-promotion-wizard/terms](#/volunteer-promotion-wizard/terms) | GET | Volunteers () | ALL | Volunteer Promotion Wizard (Step-1) | To get the consent provided by a user | Rajesh Mahendran + Prakhar Seth/Parth Barot |  Meena (https://github.com/orgs/saayam-for-all/projects/7/views/5?pane=issue&itemId=76513614&issue=saayam-for-all%7Cvolunteer%7C9)| 
|  | [/volunteer-promotion-wizard/terms](#/volunteer-promotion-wizard/terms) | POST | Volunteers () | ALL | Volunteer Promotion Wizard (Step-1) | To update the government id provided by a user | Vamsi Bulusu + Prakhar Seth/Parth Barot | Meena |
|  | [/volunteer-promotion-wizard/gov-id](#/volunteer-promotion-wizard/gov-id) | GET | Volunteers () | ALL | Volunteer Promotion Wizard (Step-2) | To get the government id uploaded by a user | Rajesh Mahendran + Prakhar Seth/Parth Barot | Meena (https://github.com/orgs/saayam-for-all/projects/7/views/5?pane=issue&itemId=76511737&issue=saayam-for-all%7Cwebapp%7C79) | 
|  | [/volunteer-promotion-wizard/gov-id](#/volunteer-promotion-wizard/gov-id) | POST | Volunteers () | ALL | Volunteer Promotion Wizard (Step-2) | To update the government id provided by a user | Vamsi Bulusu + Prakhar Seth/Parth Barot | Meena (https://github.com/orgs/saayam-for-all/projects/7/views/5?pane=issue&itemId=76511737&issue=saayam-for-all%7Cwebapp%7C79) |
| ☑️ | [/volunteer-promotion-wizard/skills](#/volunteer-promotion-wizard/skills) | GET | Volunteers () | ALL | Volunteer Promotion Wizard (Step-3) | To get the total list of available skills | Sai Revanth Tummala + Prakhar Seth/Parth Barot | Sai Revanth Tummala | 
| ☑️ | [/volunteer-promotion-wizard/skills](#/volunteer-promotion-wizard/skills) | POST | Volunteers () | ALL | Volunteer Promotion Wizard (Step-3) | To update the skills list selected by a user | Sai Revanth Tummala + Prakhar Seth/Parth Barot | Sai Revanth Tummala |
|  | [/volunteer-promotion-wizard/availability](#/volunteer-promotion-wizard/availability) | GET | Volunteers () | ALL | Volunteer Promotion Wizard (Step-4) | To get the calamity check-box status and availability time windows already selected by the user | Sai Revanth Tummala + Prakhar Seth/Parth Barot |  |
|  | [/volunteer-promotion-wizard/availability](#/volunteer-promotion-wizard/availability) | POST | Volunteers () | ALL | Volunteer Promotion Wizard (Step-4) | To update the calamity check-box status and availability time windows of a user | Sai Revanth Tummala + Prakhar Seth/Parth Barot |  |
| ☑️ | [/profile/basic-info](#/profile/basic-info) | GET | Volunteers () | ALL | Profile Section(Your Profile) | To get the profile information of a user | Deepika/Deekshita + Ashan Deen | Himanshu Rathi |
| ☑️ | [/profile/basic-info](#/profile/basic-info) | POST | Volunteers () | ALL | Profile Section(Your Profile) | To update the profile information of a user | Deepika/Deekshita + Ashan Deen | Himanshu Rathi |
| ☑️ | [/profile/personal-info](#/profile/personal-info) | GET | Volunteers () | ALL | Profile Section(Personal Information) | To get the personal information of a user | Deepika/Deekshita + Ashan Deen | Himanshu Rathi  |
| ☑️ | [/profile/personal-info](#/profile/personal-info) | POST | Volunteers () | ALL | Profile Section(Personal Information) | To update the personal information of a user | Deepika/Deekshita + Ashan Deen | Himanshu Rathi  |
|  | [/profile/organization-details](#/profile/organization-details) | GET | Volunteers () | ALL | Profile Section(Organization Details) | To get the organization details of a user | Deepika/Deekshita + Ashan Deen |  |
|  | [/profile/personal-info](#/profile/organization-details) | POST | Volunteers () | ALL | Profile Section(Organization Details) | To update the organization details of a user | Deepika/Deekshita + Ashan Deen |  |
|  | [/profile/notification-status](#/profile/notification-status) | GET | Volunteers () | ALL | Profile Section(Notification Status) | To get the notification status of a user | Deepika/Deekshita + Ashan Deen |  |
|  | [/profile/notification-status](#/profile/notification-status) | POST | Volunteers () | ALL | Profile Section(Notification Status) | To update the notification status of a user | Deepika/Deekshita + Ashan Deen |  |
|  | [/dashboard/my-requests](#/dashboard/my-requests) | GET | Request () | ALL | Dashboard Page(My Requests) | To get the requests created by a user | Gaurav/Deekshita + Rashmi |  |
|  | [/dashboard/other-requests](#/dashboard/other-requests) | GET | Request () | ALL | Dashboard Page(Other Requests) | To get the other requests | Gaurav/Deekshita + Rashmi |  |
|  | [/dashboard/managed-requests](#/dashboard/managed-requests) | GET | Request () | ALL | Dashboard Page(Managed Requests) | To get the managed requests | Gaurav/Deekshita + Rashmi |  |
|  | [/dashboard/requests/{request-id}/description](#/dashboard/requests/{request-id}/description) | GET | Request () | ALL | Dashboard Page -> Click on any request id | To get the description of a particular request-id | Gaurav/Deekshita + Rashmi |  |
|  | [/dashboard/requests/{request-id}/description](#/dashboard/requests/{request-id}/description) | POST | Request () | ALL | Dashboard Page -> Click on any request id | User can edit description | Gaurav/Deekshita + Rashmi |  |
|  | [/dashboard/requests/{request-id}/comments](#/dashboard/requests/{request-id}/comments) | GET | Request () | ALL | Dashboard Page -> Click on any request id | To get the comments associated with that request | Gaurav/Deekshita + Rashmi |  |
|  | [/dashboard/requests/{request-id}/comments](#/dashboard/requests/{request-id}/comments) | POST | Request () | ALL | Dashboard Page -> Click on any request id | User can submit a new comment | Gaurav/Deekshita + Rashmi |  |
|  | [/help-request](#/help-request) | POST | Request () | ALL | Dashboard Page -> Create Help Request -> Submit | User can submit a new help request | Gaurav/Mounika + Prakhar Seth |  |
|  | [/notifications](#/notifications) | GET | Request () | ALL | Dashboard Page -> Notification Icon | To get the notifications associated with a user | Bhavesh Sidhwani + Parth Barot |  |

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
