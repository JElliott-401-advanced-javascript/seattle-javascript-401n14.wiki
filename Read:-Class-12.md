# **Bearer Authorization**

**JSON Web Tokens** - a way of sending secure information between parties as a JSON object. They can be signed using a public key or a secret key. 

### When to use them:

Authorization - most common, used for accessing outside accounts

Information exchange - good for secure transmission of information between parties.

### Structure:

* Header: 2 parts, the type of token (JWT) and the signing algorithm (ex. HMAC SHA256 or RSA). 
   {
     "alg": "HS256",
     "typ": "JWT"
      }

* Payload: Contains the claims. The claims are statements and additional data.
   {
     "sub": "1234567890",
     "name": "John Doe",
     "admin": true
      }

* Signature: Used to insure that the information wasn't changed along the way. 
    HMACSHA256(
      base64UrlEncode(header) + "." +
      base64UrlEncode(payload),
      secret)

So.... header.payload.signature