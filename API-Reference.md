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

# Resources
The API is organized around resources, which you can consume using HTTP. It leverages HTTP response codes to communicate state about each request.

## Registration

### POST /users/registration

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