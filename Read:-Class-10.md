**Basic Auth**

Server Side - Responds to the Authentication requests with either a status of "HTTP 401 Unauthorized" or a "WWW-Authenticate" field. The field sometimes may include a charset parameter. 

Client Side - Sends authorization credentials to the server via the "Authorization" field. The field is constructed using the Username:Password, and the string is then encoded. The encoded string is proceed by the type of encoding and a space, ex. "Basic lskajslklaksdjf"

URL encoding - When the username and password are sent via the HTTP protocol, ex. https://Jessica:MySecretPassword@www.soeasytocrack.com/index.html