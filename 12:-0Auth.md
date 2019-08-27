## 0Auth 2.0
* Roles
   * Third-party application / client: wants access to the user's account
   * API: the server the client uses to access the user's information
   * Authorization server: what the user uses to approve or deny the client's request
   * User: owns the resources, gives access to the client
* Grant types
   * Authorization code: usually for web server, browser and mobile apps
   * Password: username and password exchanged for access token directly
   * Client credentials
* Web Server Apps
   * Most commonly encounter 0Auth with web server applications
   * Can use client secret to communicate with authorization server
   * If the user allows access, server will exchange auth code for access token and expiration time. 
   * With REST APIs, an create middleware to verify tokens
* Single-Page Apps
   * Run entirely on the browser, source code is available, therefore the secret is not used because confidentiality cannot be guaranteed. 
   * Uses access token without taking in client secret. 
* Mobile Apps
   * Also cannot maintain confidentiality, therefore also doesn't use client secret.
 
   