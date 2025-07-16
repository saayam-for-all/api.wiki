# Saayam REST-API Documentation

# API Team Status
|Active Members| 11/01/24 | 10/25/24 |
| :---: | :---: | :---: |
|Riya|Done with the token authorization part and need to work on lambda functions|Completed local development(asked to share demo video again)|
|Himanshu Rathi|-|-|
|Aarati|-|-|
|Jason|Need to check whether organization details are required for MVP|-|
|Mounika|Done with the create help request api|Getting some error in Lambda functionality and will be checking that|
|Thanmayee Akula Ramesh|-|(new member)checking online resources|
|Aakash Ramachandran|-|(new member)checking online resources|
|-|-|-|

# API List

**Status**: Implementation Complete(✅) **|** Implementation In Progress(☑️)

## Request Details

| Status | API | METHOD | Backend-Service (Owner/Contact) | User-Group Access | Client Feature | Short Description | Assignor (web-app + mobile-app) | Assignee |
| :---: | --- | :---: | :---: | :---: | :---: | --- |:---: | :---: |
|  | [/requests/v0.0.1/record/{request_id}](#get-request-details) | GET | Requests | ALL | Request Details | Get Request Details | | |
|  | [/requests/v0.0.1/record/{request_id}](#update-request-details) | PUT | Requests | ALL | Request Details | Update Request Details | | |
|  | [/requests/v0.0.1/record/{request_id}/comments](#get-comments) | GET | Requests | ALL | Comments | Get Comments | | |
|  | [/requests/v0.0.1/record/{request_id}/comments](#update-comments) | PUT | Requests | ALL | Comments | Update Comments | | |
|  | [[/ml/v0.0.1/record/{request_id}/emergencyContact](#get-emergency-contact) | GET | ML | ALL | Emergency Contact | Get Emergency Contact (country=US) | | |
| ✅ | [/mobileapp/genai/v0.0.1/generate_answer](#fetch-more-information) | POST | GenAI | ALL | AI Integration | Fetch More Information - Available as REST API & integrated with webapp/mobileapp | | |
|  | [/volunteers/v0.0.1/record/{request_id}/](#get-available-volunteers) | GET | Volunteers | ALL | Volunteer Management | Get list of available Volunteers | | |
|  | [/volunteers/v0.0.1/record/{request_id}/](#get-assigned-volunteers) | GET | Volunteers | ALL | Volunteer Management | Get already assigned volunteers | | |
|  | [/volunteers/v0.0.1/record/{request_id}/](#update-assigned-volunteers) | PUT | Volunteers | ALL | Volunteer Management | Update assigned volunteers | | |
|  | [/volunteerorgs/v0.0.1/record/{request_id}/organizations](#get-volunteer-organizations) | GET | Volunteer Organizations | ALL | Organization Management | Get Volunteer Organizations | | |
|  | [/volunteerorgs/v0.0.1/record/{request_id}/organizations](#update-volunteer-organizations) | PUT | Volunteer Organizations | ALL | Organization Management | Update Volunteer Organizations | | |
|  | [/volunteers/v0.01/getAssignedVolunteer/{request_id}](#get-assigned-volunteer-edit) | GET | Volunteers | ALL | Request Edit | Get Assigned Volunteer for 'Edit request' | | |

## Create Help Request

| Status | API | METHOD | Backend-Service (Owner/Contact) | User-Group Access | Client Feature | Short Description | Assignor (web-app + mobile-app) | Assignee |
| :---: | --- | :---: | :---: | :---: | :---: | --- |:---: | :---: |
|  | [/ml/v0.0.1/timeBasedFraudDetection](#time-based-fraud-detection) | GET | ML | ALL | Fraud Detection | Time based fraud detection | | |
|  | [/requests/v0.0.1/help-request](#create-help-request) | POST | Requests | ALL | Help Request | Create help request | | |

## Dashboard

| Status | API | METHOD | Backend-Service (Owner/Contact) | User-Group Access | Client Feature | Short Description | Assignor (web-app + mobile-app) | Assignee |
| :---: | --- | :---: | :---: | :---: | :---: | --- |:---: | :---: |
|  | [/requests/v0.0.1/get-requests](#get-user-help-requests) | GET | Requests | ALL | Dashboard | Get user's help requests | | |
|  | [/requests/v0.0.1/managed-requests](#get-managed-help-requests) | GET | Requests | ALL | Dashboard | Get managed help requests | | |
|  | [/volunteer/v0.01/isAddressFilled](#get-address-flag) | GET | Volunteers | ALL | Profile | Get if user has filled address flag | | |
|  | [/Volunteer/v0.01/getProfilePic](#get-profile-picture) | GET | Volunteers | ALL | Profile | Get Profile Picture | | |
|  | [/volunteer/v0.0.1/getUserId](#get-user-id-from-email) | POST | Volunteers | ALL | User Management | Get User Id from email | | |

## Volunteer

| Status | API | METHOD | Backend-Service (Owner/Contact) | User-Group Access | Client Feature | Short Description | Assignor (web-app + mobile-app) | Assignee |
| :---: | --- | :---: | :---: | :---: | :---: | --- |:---: | :---: |
| ✅ | [/0.0.1/users](#user-creation-get) | GET | Users | ALL | User Management | User Creation (From Volunteer micro list) | | |
| ✅ | [/0.0.1/users](#user-creation-post) | POST | Users | ALL | User Management | User Creation | | |
|  | [/0.0.1/users](#user-creation-pagination) | GET | Users | ALL | User Management | User Creation With Pagination (?page=1&size=10) | | |
|  | [/0.0.1/users/profile](#get-user-profile) | GET | Users | ALL | Profile | Get User using Profile | | |
|  | [/0.0.1/users/profile/{userId}](#update-user-profile) | POST | Users | ALL | Profile | Update User Profile using userId | | |
|  | [/0.0.1/users/profile/{userId}](#get-user-profile-by-id) | PUT | Users | ALL | Profile | Get User profile using userid | | |

## Volunteer Wizard

| Status | API | METHOD | Backend-Service (Owner/Contact) | User-Group Access | Client Feature | Short Description | Assignor (web-app + mobile-app) | Assignee |
| :---: | --- | :---: | :---: | :---: | :---: | --- |:---: | :---: |
|  | [/0.0.1/volunteers/createvolunteer](#volunteer-creation) | POST | Volunteers | ALL | Volunteer Wizard | Volunteer Creation | | |
|  | [/0.0.1/volunteers/updatevolunteer](#volunteer-update) | PUT | Volunteers | ALL | Volunteer Wizard | Update Volunteer | | |
|  | [/0.0.1/volunteers/updatestep1](#volunteer-step1) | PUT | Volunteers | ALL | Volunteer Wizard | Volunteer Step 1 | | |
|  | [/0.0.1/volunteers/updatestep2](#volunteer-step2) | PUT | Volunteers | ALL | Volunteer Wizard | Volunteer Step 2 | | |
|  | [/0.0.1/volunteers/updatestep3](#volunteer-step3) | PUT | Volunteers | ALL | Volunteer Wizard | Volunteer Step 3 | | |
|  | [/0.0.1/volunteers/updatestep4](#volunteer-step4) | PUT | Volunteers | ALL | Volunteer Wizard | Volunteer Step 4 | | |
|  | [/volunteer/v0.0.1/getStep](#get-steps-completed) | GET | Volunteers | ALL | Volunteer Wizard | Get number of steps completed in the volunteer wizard | | |
|  | [/volunteer/v0.0.1/uploadGovtId](#upload-volunteer-id) | POST | Volunteers | ALL | Volunteer Wizard | Upload volunteer ID docs to S3 | | |

## Notifications

| Status | API | METHOD | Backend-Service (Owner/Contact) | User-Group Access | Client Feature | Short Description | Assignor (web-app + mobile-app) | Assignee |
| :---: | --- | :---: | :---: | :---: | :---: | --- |:---: | :---: |
|  | [/volunteer/v0.0.1/getVolunteerMatch](#get-volunteer-match-notification) | GET | Volunteers | ALL | Notifications | Get volunteer match notification to volunteer | | |
|  | [/volunteer/v0.0.1/saveAcceptance](#save-volunteer-acceptance) | POST | Volunteers | ALL | Notifications | Save volunteer acceptance of match | | |
|  | [/volunteer/v0.0.1/getAssignedVolunteer](#get-assignment-notification) | GET | Volunteers | ALL | Notifications | Send volunteer assignment notification to user/beneficiary | | |
|  | [/request/v0.0.1/getRequestCreated](#get-request-created-notification) | GET | Requests | ALL | Notifications | Send request created notification to the User | | |

## Profile

| Status | API | METHOD | Backend-Service (Owner/Contact) | User-Group Access | Client Feature | Short Description | Assignor (web-app + mobile-app) | Assignee |
| :---: | --- | :---: | :---: | :---: | :---: | --- |:---: | :---: |
|  | [/volunteer/v0.0.1/updateGovtId](#update-volunteer-id) | PUT | Volunteers | ALL | Profile | Update volunteer ID docs to S3 | | |
|  | [/volunteer/v0.0.1/getSkills](#get-volunteer-skills) | GET | Volunteers | ALL | Profile | Get volunteer skills | | |
|  | [/volunteer/v0.0.1/updateSkills](#update-volunteer-skills) | PUT | Volunteers | ALL | Profile | Update volunteer skills | | |
|  | [/volunteer/v0.0.1/getAvailability](#get-volunteer-availability) | GET | Volunteers | ALL | Profile | Get volunteer availability | | |
|  | [/volunteer/v0.0.1/updateAvailability](#update-volunteer-availability) | PUT | Volunteers | ALL | Profile | Update volunteer availability | | |
|  | [/volunteer/v0.0.1/getPreferences](#get-user-preferences) | GET | Volunteers | ALL | Profile | Get user preferences | | |
|  | [/volunteer/v0.0.1/addPreferences](#add-user-preferences) | POST | Volunteers | ALL | Profile | Add user preferences | | |
|  | [/volunteer/v0.0.1/updatePreferences](#update-user-preferences) | PUT | Volunteers | ALL | Profile | Update user preferences | | |
|  | [/volunteer/v0.0.1/uploadProfilePic](#add-profile-picture) | POST | Volunteers | ALL | Profile | Add Profile picture | | |
|  | [/volunteer/v0.0.1/getPicture](#get-profile-picture-profile) | GET | Volunteers | ALL | Profile | Get profile picture | | |
|  | [/volunteer/v0.0.1/updatePicture](#update-profile-picture) | PUT | Volunteers | ALL | Profile | Update profile picture | | |
|  | [/volunteer/v0.0.1/getPersonalinfo](#get-personal-information) | GET | Volunteers | ALL | Profile | Get Personal Information | | |
|  | [/volunteer/v0.0.1/updatePersonalinfo](#update-personal-information) | PUT | Volunteers | ALL | Profile | Update Personal Information | | |
|  | [/volunteer/v0.0.1/getOrgdetails](#get-organisation-details) | GET | Volunteers | ALL | Profile | Get Organisation Details | | |
|  | [/volunteer/v0.0.1/updateOrgdetails](#update-organisation-details) | PUT | Volunteers | ALL | Profile | Update Organisation Details | | |
|  | [/volunteer/v0.0.1/updateProfile](#update-your-profile) | PUT | Volunteers | ALL | Profile | Update Your Profile (Profile info) | | |
# API Documentation

## /volunteer/v0.0.1/getSkills <a id='/volunteer/v0.0.1/getSkills'></a>
### GET
* **Response**: JSON object containing the available skills list
* **Description**: Returns the JSON object received from the volunteer micro-service
### POST
* **Request**: JSON object that has the user's selected skills
* **Description**: Calls the volunteer micro-service with the received JSON object

## /volunteer/v0.0.1/updateSkills <a id='/volunteer/v0.0.1/updateSkills'></a>
### GET
* **Response**: JSON object containing all the availability time windows and calamity check-box status of a user
* **Description**: Returns the JSON object received from the volunteer micro-service
### POST
* **Request**: JSON object containing all the availability time windows and calamity check-box status of a user
* **Description**: Calls the volunteer micro-service with the received JSON object

# Implementation steps followed for skills api:
* Command to get JWT token -
```
aws cognito-idp admin-initiate-auth --user-pool-id <USER_POOL_ID> --client-id <CLIENT_ID> --auth-flow ADMIN_NO_SRP_AUTH --auth-parameters USERNAME=<EMAIL>,PASSWORD=<PASSWORD>
```
### GET - Method:
#### 1. Method Request:
* In `Authorization`, select cognito authorizer
* In `Request validator`, select appropriate validation option(`None` in this case)

#### 2. Integration Request: 
* Used below **`Mapping Template`**
```json
{
  "httpMethod": "$context.httpMethod",
  "cognitoEmail": "$context.authorizer.claims['email']",
  "cognitoGroups": "$context.authorizer.claims['cognito:groups']"
}
```

#### 3. Integration Response:
* Used below **`Mapping Template`**
```javascript
#set($inputRoot = $input.path('$'))
#set($context.responseOverride.status = $inputRoot.statusCode)
$input.json('$')
```

### POST - Method:
#### 1. Method Request:
* In `Authorization`, select cognito authorizer
* In `Request validator`, select appropriate validation option(`Validate body` in this case)
* Used below Model for **`Request-body`**
```json
{
  "$schema": "http://json-schema.org/draft-04/schema#",
  "title": "CheckedCategoriesModel",
  "type": "object",
  "properties": {
    "checkedCategories": {
      "type": "object",
      "description": "A required object for checked categories",
      "additionalProperties": {
        "type": "object",
        "description": "Subcategories can have nested objects"
      }
    }
  },
  "required": [
    "checkedCategories"
  ]
}
```
* **References:** 
  - https://docs.aws.amazon.com/apigateway/latest/developerguide/models-mappings-models.html
  - https://docs.aws.amazon.com/apigateway/latest/developerguide/rest-api-develop-models-mapping-examples.html

#### 2. Integration Request:
* Used below **`Mapping Template`**
```json
{
  "httpMethod": "$context.httpMethod",
  "cognitoEmail": "$context.authorizer.claims['email']",
  "cognitoGroups": "$context.authorizer.claims['cognito:groups']",
  "body": $input.body
}
```
* **References:** 
  - https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-mapping-template-reference.html
  - https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html?icmpid=apigateway_console

#### 3. Integration Response:
* Used below **`Mapping Template`**
```javascript
#set($inputRoot = $input.path('$'))
#set($context.responseOverride.status = $inputRoot.statusCode)
$input.json('$')
```
* **References:** 
  - https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-override-request-response-examples.html
  - https://repost.aws/knowledge-center/api-gateway-status-codes-rest-api
  - https://kennbrodhagen.net/2016/03/09/how-to-return-a-custom-error-object-and-status-code-from-api-gateway-with-lambda/
  - https://ncoughlin.com/posts/aws-pass-errors-from-lambda-to-api-gateway
  - https://docs.aws.amazon.com/apigateway/latest/developerguide/handle-errors-in-lambda-integration.html

### Lambda Function Should Handle All Types Of Methods(GET,POST,...) If Possible:
```javascript
export const handler = async (event) => {
    try {
        console.log("Event: ", JSON.stringify(event, null, 2));

        // Extract variables from the event object
        const httpMethod = event.httpMethod;
        const cognitoEmail = event.cognitoEmail;
        const cognitoGroups = event.cognitoGroups;
        const body = event.body;

        // Initialize response structure
        const response = {
            "statusCode": 200,
            "data": ""
        };

        // Handle GET method
        if (httpMethod === "GET") {
            // Check if necessary variables are available
            if (!cognitoEmail) {
                response.statusCode = 400;
                response.data = {
                    error: "Missing required cognitoEmail."
                };
                return response;
            }

            // Mock data processing for GET
            const data = {
                message: `Will send the user-email (${cognitoEmail}) to volunteer microservice and get the user skills data`,
                groups: `You belong to groups: ${cognitoGroups}`
            };

            // Return success response
            response.data = data;
            return response;
        }
        // Handle POST method
        else if (httpMethod === "POST") {
            if (!body || !cognitoEmail) {
                response.statusCode = 400;
                response.data = {
                    error: "Missing request body or cognitoEmail."
                };
                return response;
            }

            if (!body.hasOwnProperty("notify")) {
                response.statusCode = 400;
                response.data = {
                    error: "Missing the notify field"
                };
                return response;
            }

            // Mock data processing for POST
            const result = {
                requestBody: body,
                message: `Will send the user-email (${cognitoEmail}) and above requestBody to volunteer microservice to update the user skills data`,
                groups: `You belong to groups: ${cognitoGroups}`
            };

            // Return success response
            response.data = result;
            return response;
        }
        // Handle unsupported methods
        else {
            response.statusCode = 405;
            response.data = {
                error: `Method ${httpMethod} not allowed.`
            };
            return response;
        }
    }
    // General error handling
    catch (error) {
        console.error("Error processing request: ", error);
        return {
            "statusCode": 500,
            "data": {
                error: "Internal server error."
            }
        };
    }
};
```