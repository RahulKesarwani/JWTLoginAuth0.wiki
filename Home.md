# JWT(JSON Web Token) based Authentication with Express based server
##  **Introduction**

***

Authentication of a login module, is one of the most critical part of an application. There are many ways to achieve this. One of the way is to have JSON Web token based Auth0 Authentication. JSON Web Token (JWT) are simple JSON objects, digitally signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA. These token can be sent to the Angular application,once the user is authenticated (or logged in). Once the user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token.

