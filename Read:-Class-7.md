**Routing and Middleware**

Express

Terms - 

* Router - a mini express application that comes with routing API's (more properties listed [https://expressjs.com/en/api.html#app](https://expressjs.com/en/api.html#app).
  * .use - puts the specified middleware function(s) at the specified path, function is then executed when the base (??) of the requested path matches path.
  * .get - sends HTTP GET requests to the specified path with the specified callback functions.
  * .param - adding parameters to our callback function(s).
  

So middleware takes our request and runs it through a series of callback functions that are done before we send out our requests via our HTTP requests. 

Middleware functions:
  * have access the the req, res, and the following middleware function (aka 'next')
  * can perform multiple tasks (execute code, change req or res, end req-res cycle, call 'next')

