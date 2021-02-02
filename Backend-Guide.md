## Node
* [Introduction to Node](https://www.codecademy.com/learn/learn-node-js/modules/introduction-to-node-js/cheatsheet)
* [Node Backend Cheatsheet](https://www.codecademy.com/learn/fscp-build-a-back-end-with-node-express-js/modules/fscp-learn-node-js/cheatsheet)

## Express
* [Hello World Example](https://expressjs.com/en/starter/hello-world.html)
* [Node.js Express FrameWork Tutorial](https://www.guru99.com/node-js-express.html)
* [Code Examples](https://expressjs.com/en/starter/examples.html)
* [Real-World App Example](https://github.com/gothinkster/node-express-realworld-example-app)

## REST APIs
* [What is a REST API?](https://www.redhat.com/en/topics/api/what-is-a-rest-api)
* [REST API, Node, & Express Tutorial](https://www.freecodecamp.org/news/rest-api-tutorial-rest-client-rest-service-and-api-calls-explained-with-code-examples/)

### RESTful Key Elements
REST is a way to access resources that lie in a particular environment. For example, you could have a server that could be hosting important documents or pictures, or videos. All of these are an example of resources. If a client, say a web browser needs any of these resources, it has to send a request to the server to access these resources. Now REST services define a way on how these resources can be accessed.

The key elements of a RESTful implementation are as follows:

**1. Resources –** The first key element is the resource itself. Let assume that a web application on a server has records of several employees. Let's assume the URL of the web application is http://demo.guru99.com. Now in order to access an employee record resource via REST services, one can issue the command http://demo.guru99.com/employee/1 - This command tells the web server to please provide the details of the employee whose employee number is 1.

**2. Request Method -** These describe what you want to do with the resource. A browser issues a GET verb to instruct the endpoint it wants to get data. However, there are many other verbs available including things like POST, PUT, and DELETE. So in the case of the example http://demo.guru99.com/employee/1 , the web browser is actually issuing a GET Verb because it wants to get the details of the employee record.

**3. Request Headers –** These are additional instructions sent with the request. These might define the type of response required or the authorization details.

**4. Request Body -** Data is sent with the request. Data is normally sent in the request when a POST request is made to the REST web services. In a POST call, the client actually tells the REST web services that it wants to add a resource to the server. Hence, the request body would have the details of the resource which is required to be added to the server.

**5. Response Body –** This is the main body of the response. So in our RESTful API example, if we were to query the web server via the request http://demo.guru99.com/employee/1 , the web server might return an XML document with all the details of the employee in the Response Body.

**6. Response Status Codes –** These codes are the general codes which are returned along with the response from the web server. An example is the code 200 which is normally returned if there is no error when returning a response to the client.

### RESTful Methods
Let's assume that we have a RESTful web service is defined at the location. http://example.com/employee. When the client makes any request to this web service, it can specify any of the normal HTTP verbs of GET, POST, DELETE and PUT. 

Below is what would happen If the respective verbs were sent by the client.

    POST – This would be used to create a new employee using the RESTful web service
    GET - This would be used to get a list of all employee using the RESTful web service
    PUT - This would be used to update all employee using the RESTful web service
    DELETE - This would be used to delete all employee using the RESTful services

Let's take a look from a perspective of just a single record. Let's say there was an employee record with the employee number of 1.

The following actions would have their respective meanings.

    POST – This would not be applicable since we are fetching data of employee 1 which is already created.
    GET - This would be used to get the details of the employee with Employee no as 1 using the RESTful web service
    PUT - This would be used to update the details of the employee with Employee no as 1 using the RESTful web service
    DELETE - This is used to delete the details of the employee with Employee no as 1

![RESTAPI](https://www.guru99.com/images/3-2016/032316_0816_RESTfulWebS1.png)

## Requests
### HTTP GET request

HTTP `GET` requests are made with the intention of retrieving information or data from a source (server) over the web.

`GET` requests have no body, so the information that the source requires, in order to return the proper response, must be included in the request URL path or query string.

### JSON: JavaScript Object Notation

JSON or _JavaScript Object Notation _is a data format suitable for transporting data to and from a server.

It is essentially a slightly stricter version of a Javascript object. A JSON object should be enclosed in curly braces and may contain one or more property-value pairs. JSON names require double quotes, while standard Javascript objects do not.
```javascript
const jsonObj = {
  "name": "Rick",
  "id": "11A",
  "level": 4  
};
```
### JSON Formatted response body

The `.json()` method will resolve a returned promise to a JSON object, parsing the body text as JSON.

The example block of code shows `.json()` method that returns a promise that resolves to a JSON-formatted response body as a JavaScript object.
```javascript
fetch('url-that-returns-JSON')
.then(response => response.json())
.then(jsonResponse => {
  console.log(jsonResponse);
});
```
### Fetch API Function

The Fetch API function `fetch()` can be used to create requests. Though accepting additional arguments, the request can be customized. This can be used to change the request type, headers, specify a request body, and much more as shown in the example block of code.
```javascript
fetch('https://api-to-call.com/endpoint', {
  method: 'POST',
 body: JSON.stringify({id: "200"})
}).then(response => {
  if(response.ok){
      return response.json();  
  }
    throw new Error('Request failed!');
}, networkError => {
  console.log(networkError.message);
}).then(jsonResponse => {
  console.log(jsonResponse);
})
```

### async await syntax

The `async…await` syntax is used with the JS Fetch API `fetch()` to work with promises. In the code block example, we see the keyword `async` placed in the function. This means that the function will return a `promise`. The keyword `await` makes the JavaScript wait until the problem is resolved.
```javascript
const getSuggestions = async () => {
  const wordQuery = inputField.value;
  const endpoint = `${url}${queryParams}${wordQuery}`;
  try{
const response = __~await~__ __~fetch(endpoint, {cache: 'no-cache'});
    if(response.ok){
      const jsonResponse = await response.json()
    }
  }
  catch(error){
    console.log(error)
  }
}
```

### promise url parameter fetch api

A JavaScript Fetch API is used to access and manipulate requests and responses within the HTTP pipeline, fetching resources asynchronously across a network.

A basic `fetch()` request will accept a URL parameter, send a request and contain a success and failure promise handler function.

In the example, the block of code begins by calling the `fetch()` function. Then a `then()` method is chained to the end of the `fetch()`. It ends with the response callback to handle success and the rejection callback to handle failure.
```javascript
fetch('url')
.then(
  response  => {
    console.log(response);
  },
 rejection => {
    console.error(rejection.message);
);
```
### ok property fetch api

In a Fetch API function `fetch()` the `ok` property of a response checks to see if it evaluates to `true` or `false`. In the code example the `.ok` property will be `true` when the HTTP request is successful. The `.ok` property will be `false` when the HTTP request is unsuccessful.
```javascript
    fetch(url, {
    method: 'POST',
    headers: {
      'Content-type': 'application/json',
      'apikey': apiKey
    },
    body: data
  }).then(response => {
    if (response.ok) {
      return response.json();
    }
    throw new Error('Request failed!');
  }, networkError => {
    console.log(networkError.message)
  })
}
```