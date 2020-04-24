#Routes

## SignUp routes for 
###  Students
type= POST
/api/v1/studens/signup
- request body 
`{"email": "puneettiwari61@gmail.com",
"password": "puneet61", batch: 12, name: "puneet"}`

- response body 
`{"success": true, "student": {name: "Puneet, "email": "puneettiwari61@gmail.com", batch: 12}, "token":"asdfghjkdfcvgchjbjcasdc",isMentor:false}`

### Mentors
type= POST
/api/v1/mentors/signup

- request body
`{"email": "puneettiwari61@mentor.com",
"password": "mentor", name: "Puneet"}`

- response body 
`{"success": true, "mentor": {name: "Puneet", "email": "puneettiwari61@mentor.com"}, "token":"asdfghjkdfcvgchjbjcasdc", isMentor:true}`

## Login routes for 
###  students 
type= POST
/api/v1/students/login
- request body 
`{"email": "puneettiwari61@gmail.com",
"password": "puneet61"}`

- response body 
`{"success": true, "student": {name: "Puneet, "email": "puneettiwari61@gmail.com", batch: 12}, "token":"asdfghjkdfcvgchjbjcasdc",isMentor:false}`


### Employer 
type= POST
/api/v1/employers/login

- request body
`{"email": "puneettiwari61@naukari.com",
"password": "mentor"}`

- response body 
`{"success": true, "mentor": {name: "Puneet", "email": "puneettiwari61@mentor.com"}, "token":"asdfghjkdfcvgchjbjcasdc", isMentor:true}`

## Identifying current user
Type = GET
/api/v1/current

- request headers key 
 ["authorization"]: token
- response 
`{"success": true, "user": {name: "Puneet", "email": "puneettiwari61@mentor.com"}, "token":"asdfghjkdfcvgchjbjcasdc", isMentor:true}`

## Get all todos
- authorization required
Type = GET
/api/v1/todos

-response body 
`{todos: []}`

## Get all todos
- MENTOR authorization required
Type = POST
/api/v1/todos/create
- request body 
{title: "hey its a todo"}
-response body 
{title: "hey its a todo", completed: false, createdBy: "idkm32lkml32knml32km"}







