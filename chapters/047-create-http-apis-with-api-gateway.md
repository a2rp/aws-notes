# Chapter 047 - Create HTTP APIs with API Gateway

## What API Gateway does

Amazon API Gateway helps create managed APIs that accept requests and connect them to backends such as Lambda functions, containers, or other HTTP services. It can handle routing, authorization integration, throttling, request validation, and monitoring features depending on API type.

Common API patterns include REST APIs, HTTP APIs, and WebSocket APIs. Their capabilities and pricing differ. Select an API type based on required features, protocol, authorization, transformations, and cost.

## Request flow

A basic API request has:

- An HTTP method such as `GET`, `POST`, `PUT`, or `DELETE`
- A path such as `/books/17`
- Headers and optional query parameters
- An optional request body, often JSON
- A backend integration
- A response status, headers, and optional body

Example:

~~~http
GET /books/17
Accept: application/json
~~~

The API can route this request to a function that validates the identifier and reads the corresponding record.

## Routes and stages

A route connects a method and path to an integration. A stage represents a deployment environment or version of the API, such as development or production. Deployments should be repeatable and versioned so changes can be reviewed before production.

## Protect the API

Authentication proves the caller's identity. Authorization decides which operations that identity may perform. API keys can identify usage plans in supported API types, but should not be treated as a substitute for user authentication or authorization.

Use throttling and quotas to help protect backends from excessive requests. Validate input and apply authorization at the correct layer. CORS settings control which browser origins may read responses; CORS is not an authentication mechanism.

## Example: route table

~~~text
GET /books       -> list books
GET /books/{id}  -> get one book
POST /reviews    -> create review
~~~

The backend should still validate that the caller can access the requested book or submit a review. A hidden button in the browser is not an authorization control.

## Exercises with answers

### 1. What does an API route connect?

**Answer:** A method and path to an integration or backend action.

### 2. Does CORS prove that a user is authenticated?

**Answer:** No. CORS is a browser cross-origin policy. Authentication and authorization need separate controls.

### 3. Should an API key alone be used as a user login credential?

**Answer:** No. API keys can support usage identification in some API configurations, but they are not a substitute for proper user authentication and authorization.

### 4. Why configure throttling?

**Answer:** It can limit request rates and help protect the backend from overload or excessive usage.

## Solved coding challenge: route API requests

Write a simple Python router that matches a method and path to an operation.

~~~python
routes = {
    ("GET", "/books"): "list_books",
    ("GET", "/books/{id}"): "get_book",
    ("POST", "/reviews"): "create_review",
}

def resolve(method, path):
    return routes.get((method, path), "not_found")

print(resolve("GET", "/books"))
print(resolve("DELETE", "/books"))
~~~

**Expected output:**

~~~text
list_books
not_found
~~~

This exact-match example does not parse path parameters. A real router must validate path values, authenticate the request, authorize the action, and handle errors consistently.

## Key takeaways

API Gateway provides managed API entry points and routes requests to backends. Configure authentication, authorization, validation, throttling, stages, and CORS for their distinct purposes. Protect the backend as well as the public API surface.

## References

- [Amazon API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [Choosing an API type](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
