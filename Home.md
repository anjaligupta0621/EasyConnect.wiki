# Backend Documentation
* API Documentation
* DataBase Models

## Api Documentation
### Api Authentication
In order to successfully authenticate the request you must provide the token to validate the API.We are using http request for operations.

### Api End Points
Queries begin with the same root Url for all the request. Currently using the http client for the request.
The exposed endpoints are -
* /check
* /login
* /signup
* //getJobById
* /postJob

#### /check
Send a request to check whether the server is running or not.

#### POST /Login
* Send a request to authenticate the User. If the user present in the Database then it login successful.
* Requested URL is http://localhost:8081/login 
* Example here with JSON Parameters which we need to pass in body: 
```yaml
{
    "Email" : "richagupta@ufl.edu",
    "Password" : "12345678"
}
```
* Response will be a JSON with the Recruiter Details
```yaml
URL Params
None
Data Params
None
Headers
Content-Type: application/json
Success Response:
Code: 200
Content:
