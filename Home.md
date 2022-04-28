Welcome to the Hilbert wiki!

REST Endpoints are documented on Swagger, avaliable at /api/v1/docs.

**WebSocket endpoints**

> /project/{project_id}/ws - only sends information about project with specified _id_

Data is sent in the format:

`{
"event":"EventAction",
"projectId":"{projectId}"
}`

EventAction is one of:
* FileAdded
* FileDeleted
* ModelTraining
* ProjectDeleted
