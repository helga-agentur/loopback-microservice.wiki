# Abstract

The purpose of this document is to describe how to handle errors in our microservice stack.
Not handling errors or handling the in a worn manner clan lead do very nasty debugging to be able to isolate and fix an error therefore the error handling in the stack shall follow the same strategy across all our services.

## Sources: 

Some recommendations for good sources for general know-how about error handling.

- [A good article on general error handling in Node.js by Joyent](https://www.joyent.com/node-js/production/design/errors
)
- [The Looback Error Object](https://loopback.io/doc/en/lb3/Error-object.html)
- [Stackoverflow](https://stackoverflow.com/questions/7310521/node-js-best-practice-exception-handling)

# Error Handling

- A function shall handle it's errors in a consistent way. Which means a function never throws and returns errors.  
- The client shall be able to handle the errors.  
- The MicroserviceError Object shall be used to create errors.   
- Errors shall have a `message`, `status-code`, `name`, `microserviceName` and `serverName`.  
  - The error `message` shall be as descriptive as possible and human readable so the client knows what to do about the failing request.
  - The `status-code shall` be a [HTTP Status Code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)
  - The `name` shall a symbolic value of the error.
  - The `microserviceName` shall contain the name of the service creating the Error.
  - The `serverName` shall contain the name of the server the application is running on.
An error shall not crash the application. (Except for Bugs)  

## Request ID's

Each request shall be propagated with a UUID4 request id if not set by the client.
Therefor a loopback component shall be created.

## Loopback Middelware

Create a loopback middleware similar to the [strong error handler](https://github.com/strongloop/strong-error-handler)
the middleware shall log the errors to a remote error service like [logz.io](https://logz.io/)