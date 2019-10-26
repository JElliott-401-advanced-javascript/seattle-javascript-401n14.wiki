Router (mini application) - 'let router = express.Router();'

Sample syntax:

app.get('/', function (req, res) {
  res.send('GET request to the homepage')
});

Options for app.___
* .use
* .get
* .param
* route

Sample Application - what the setup could look like
* Basic routes - to 'pages'
* Route middleware - basic middleware
* Route with parameters - middleware with added requirements
* Route Middleware for parameters - validation for specific requirements
* Login routes - using GET and POST on a /login route

