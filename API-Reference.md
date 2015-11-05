# Introduction
The service allows you to add face authentication to your application by consuming functional endpoints that allow you register, authenticate and train your user's face profiles.

# Live documentation
As an alternative to this documentation, you can a live test the API by starting up the service and visiting [http://localhost:8080/index.html](http://localhost:8080/index.html). This docs are automatically generated in [Swagger](http://swagger.io/) format.

# Authentication
All API calls must be authenticated using an API key header. An API key must be generated using the _repl_:

```
x-api-key: abcde-efhd-dhdhdh-jdkdld
```

# Content type
All requests and responses are in JSON format. All requests must specify the corresponding content type header:

```
content-type: application/json
```

# Response codes
The service uses HTTP response codes to tell whether the request was successful or returned an error. 

HTTP code  | Description
------------- | -------------
200  | The request was successful.
201  | The request was created.
400  | Bad content format. The JSON format may be incorrectly formatted or is missing data.
401  | Not authorized. The biometric template does not match the database.
404  | Not found. The requested resource (ie. user) was not found.
500  | Server error. There is a problem in the server side.

Data schema for each resource, including errors, can be found in the Swagger documentation.

# Resources
The API is organized around resources, which you can consume using HTTP. It leverages HTTP response codes to communicate state about each request.

## Registration

### POST /users/registration
Registers a new user account.

```json
{
  "username": "string",
  "template-1": "string",
  "template-2": "string",
  "identification": "string"
}
```

#### Response
```
200 OK
```

```json
{
  "username": "string"
}
```
## Authentication

### POST /users/authentication/by-username
Authenticates a user by its registered username and biometric template.

```json
{
  "username": "string",
  "template": "string"
}
```

#### Response
```
200 OK
```

```json
{
  "result": true,
  "username": "string",
  "time": "string"
}
```

### POST /users/authentication/by-identification
Authenticates a user by its registered identification and biometric template.

```json
{
  "identification": "string",
  "template": "string"
}
```

#### Response
```
200 OK
```

```json
{
  "result": true,
  "username": "string",
  "time": "string"
}
```

### POST /users/retraining/by-identification
Retrains an user biometric template by its identification.

```json
{
  "identification": "string",
  "template": "string"
}
```

#### Response
```
200 OK
```

```json
{
  "username": "string"
}
```

### POST /users/retraining/by-username
Retrains an user biometric template by its username.

```json
{
  "username": "string",
  "template": "string"
}
```

#### Response
```
200 OK
```

```json
{
  "username": "string"
}
```

## Accounts query
### GET /users/[username]
Checks whether a username is registered in the service where _[username]_ is the registered username being queried.

#### Response
```
200 OK
```

```json
{
  "username": "string",
  "created": "2015-11-05T22:39:18.680Z",
  "last_updated": "2015-11-05T22:39:18.681Z",
  "is_active": 0,
  "is_locked": 0,
  "identification": "string"
}
```