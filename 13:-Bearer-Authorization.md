## Intro to JSON Web Tokens
* Transmits information between parties as a JSON object. 
   * Can be digitally signed using a secret or a public/private key.
   * Signed tokens: signature shows that private key holder signed it. 
   * Verifies integrity of claims contained.
   * Used for authorization or information exchange
* Authorization
   * Most common scenario
   * Only requires user to log in once.
   * Once logged in, each request will include the token. Token allows user to to access permitted routes, services, and resources.
   * Can be easily used across different domains.
   * Token sent in Authorization header using Bearer schema. 
* Structure - xxxxx.yyyyy.zzzzz
   * Header: type of token and signing algorithm.
   * Payload: contains claims (statement about entity and additional data).
      * Base64Url encoded.
   * Signature: used to verify that message wasn't changed along the way or verify the sender.

### Security
* JWT can be signed, encrypted, or both.
* Not meant for secret information as can be read by anyone. 
* Do not store sensitive data due to lack of security.
* Tokens should not be kept for longer than required.
* JWT can be encrypted with a secret key so the token cannot be intercepted and changed.
* However, JWT itself does not handle encryption. Can be done with HTTPS.