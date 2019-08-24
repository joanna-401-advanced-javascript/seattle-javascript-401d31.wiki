## Basic Access Authentication
* Method for HTTP user to provide a username and password with their request.
* Request header will have field 'Authentication' with credentials 'id:password'.
* However, there is no confidentiality, no encryption, so commonly used with HTTPS.

### Protocol
* Server side - Responds to unauthenticated requests letting them know that they are unauthenticated, and an authentication field.
* Client side - Uses the authentication field, which includes the username and password (username:password), which is then encoded into an octet sequence. 

## JSON Web Tokens (JWT)
* Transmits information between parties as a JSON object. Can be digitally signed using a secret or a public/private key.
   * Signed tokens: signature shows that private key holder signed it. Verifies integrity of claims contained.
   * Encrypted tokens: hides claims contained.
* Scenarios to use JSON Web Tokens
   * Authorization
   * Information exchange - securely transmits information
* Structure - xxxxx.yyyyy.zzzzz
   * Header: type of token and signing algorithm
   * Payload: contains claims (statement about entity and additional data)
      * Registered
      * Public
      * Private
   * Signature: used to verify that message wasn't changed along the way or verify the sender
* Comparisons to SWT and SAML
   * Less verbose compared to SAML (Security Assertion Markup Language Tokens)
   * Uses public/private key pair compared to SWT(Simple Web Tokens)
   * JWT also parses directly to objects, so easier to work with.