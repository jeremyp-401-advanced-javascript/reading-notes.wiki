# Read 02 - ExpressJS

## Review, Research, and Discussion

In your reading notes page for this class, provide answers to the following prompts. Cite any external sources

**What’s the difference between PUT and PATCH?**

To put it simply: PUT is used when updating everything about an object. Not to say that _everything_ needs to be updated, but all the information describing the object should be present.

On the other hand: PATCH should only include the information about the object that will be updated, and assume everything else will stay the same.

**Provide links to 3 services or tools that allow you to “mock” an API for development like json-server**
* <https://jsonplaceholder.typicode.com/>
* <https://mocki.io/mock-json-api>
* <https://www.npmjs.com/package/dyson>

**Compare and contrast Swagger and APIDoc.js 1 Which HTTP status codes should be sent with each type of (un)successful API call?**

>_I'm just going to assume that first part is a typo and we're not expected to know the finer points of API DLs at this point._

There are truly just too many to list. I could boil it down to just the most used ones, but that's not what the question called for. Instead I'll list the high level info and leave a link for more information. (Courtesy of [restfulapi.net](restfulapi.net)<sup>2</sup>):

- 1xx: Informational – Communicates transfer protocol-level information.
- 2xx: Success – Indicates that the client’s request was accepted successfully.
- 3xx: Redirection – Indicates that the client must take some additional action in order to complete their request.
- 4xx: Client Error – This category of error status codes points the finger at clients.
- 5xx: Server Error – The server takes responsibility for these error status codes.

[All codes and their intended usage](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

**Compare and contrast SOAP and REST**

SOAP relies on XML and tends to be fairly difficult to implement due to the fact that it is highly intolerant of errors. However it does have built in error handling, something that REST doesn't come with out of the box. REST uses methods that users and browsers are already familiar with by accessing URLs with different kinds of requests (GET, PUT, POST, DELETE, etc.)

#### Document the following Vocabulary Terms
Web Server - A piece of software that provides access to files on request, generally across the internet.  
Express - A lightweight JavaScript based web-server.  
Routing - The various paths defined to access resources on a web server.  
WRRC - Honestly... this could be anything. I'd like to think it's the "Welsh Railways Research Circle" until told otherwise.  

## Sources:
[1]: <https://www.w3schools.com/jsref/jsref_map.asp> "JavaScript Array map() Method"
[2]: <https://restfulapi.net/http-status-codes/> "HTTP Status Codes"