# !!! WARNING !!! UNDER CONSTRUCTION !!! this is just a template, not factually accurate !!!

- [Schema](#schema)
- [Parameters](#parameters)
- [Client Errors](#client-errors)
- [User Agent Required](#user-agent-required)

#### Schema
All data is sent and received as JSON.

Blank fields are can be included as 'null' or omitted.

#### Parameters
Many API methods take optional parameters. For GET requests, any parameters not specified as a segment in the path can be passed as an HTTP query string parameter:

``$ curl -i "https://api.example.com/repos/mojombo/jekyll/issues?state=closed"``

In this example, the ‘mojombo’ and ‘jekyll’ values are provided for the :owner and :repo parameters in the path while :state is passed in the query string.

For POST, PATCH, PUT, and DELETE requests, parameters not included in the URL should be encoded as JSON with a Content-Type of ‘application/x-www-form-urlencoded’:

```$ curl -i -u username -d '{"scopes":["public_repo"]}' https://api.example.com/authorizations```
#### Client Errors
There are three possible types of client errors on API calls that receive request bodies:

1. Sending invalid JSON will result in a ``400 Bad Request`` response.  
  ```
  HTTP/1.1 400 Bad Request
  Content-Length: 35

  {"message":"Problems parsing JSON"}
  ```

1. Sending the wrong type of JSON values will result in a 400 Bad Request response.
1. Sending invalid fields will result in a 422 Unprocessable Entity response.

All error objects have resource and field properties so that your client can tell what the problem is. There’s also an error code to let you know what is wrong with the field. These are the possible validation error codes:

Error Name | Description
---|---
missing | This means a resource does not exist.
missing_field | This means a required field on a resource has not been set.
invalid | This means the formatting of a field is invalid. The documentation for that resource should be able to give you more specific information.

If resources have custom validation errors, they will be documented with the resource.

#### User Agent Required
All API requests MUST include a valid ``User-Agent`` header. Requests with no ``User-Agent`` header will be rejected. We request that you use your username, or the name of your application, for the ``User-Agent`` header value. This allows us to contact you if there are problems.

Here’s an example:

``User-Agent: Awesome-Octocat-App``

If you provide an invalid ``User-Agent`` header, you will receive a ``403 Forbidden`` response:

```
$ curl -iH 'User-Agent: ' https://api.example.com/meta
HTTP/1.0 403 Forbidden
Connection: close
Content-Type: text/html

Request forbidden by administrative rules.
Please make sure your request has a User-Agent header.
Check https://developer.github.com for other possible causes.
```