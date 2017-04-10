The main challenge of correctly integrating VoicePIN into your product is safety. It is extremely important that, whatever architecture you choose, **all authorization related decisions must be made outside of environment that is accessible for users** (i.e. not in JavaScript which is executed in client's browser, not in mobile applications which are executed on client's device, etc.). Consider the following, simple, yet terribly wrong architecture:

Because the decision is made on the clients device, he may alter the code so that he may perform operations he is not authorized to. Moreover, since public API method corresponding to `yourClient.someAuthorizedOperation()` does not accept any security credentials it may be possible to call it outside of the application delivered to user. For this reason always remember to protect your public APIs like you would with normal user/password workflow (require user/password for every secure request or authenticate once with user/password and return secret session ID that will be required with every secure request).

# VoicePIN behind your back end

In this architecture VoicePIN acts somewhat like a password database and therefore must not be publicly accessible. Most of the workflow remains pretty much the same with the exception for when the user is authenticated. This is probably close to your regular user/password workflow:





