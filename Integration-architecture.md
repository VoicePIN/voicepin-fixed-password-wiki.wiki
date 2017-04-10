The main challenge of correctly integrating VoicePIN into your product is safety. It is extremely important that, whatever architecture you choose, **all authorization related decisions must be made outside of environment that is accessible for users** (i.e. not in JavaScript which is executed in client's browser, not in mobile applications which are executed on client's device, etc.). Consider the following, simple, yet terribly wrong architecture:

[[images/integration_architecture/bad_idea.png]]

Because the decision is made on the clients device, he may alter the code so that he may perform operations he is not authorized to. Moreover, since public API method corresponding to `yourClient.someAuthorizedOperation()` does not accept any security credentials it may be possible to call it outside of the application delivered to user. For this reason always remember to protect your public APIs like you would with normal username/password workflow (require username/password for every secure request or authenticate once with username/password and return secret session ID that will be required with every secure request).

# VoicePIN behind your back end

In this architecture VoicePIN acts somewhat like a password database and therefore must not be publicly accessible. Most of the workflow remains pretty much the same with the exception for when the user is authenticated.

## Classic username/password session management

For a better reference let's start with a widely known example of classic session management. This is probably close to your regular registration with user/password combination:

[[images/integration_architecture/classic_registration.png]]

And this would be an example of logging in:

[[images/integration_architecture/classic_log_in.png]]

## Voice biometrics registration (enrollment)

In order to enable voice biometric log in for a user you would first have to enroll his Voiceprint. **To be sure that you collect audio samples from a legitimate user it's best to require that he is already logged in (e.g. with a classic user/password combination)**, so we can assume that a session exists:

[[images/integration_architecture/client_enrollment.png]]

In the example above each enrollment sample arrives with a session ID. The back-end server resolves the username and related Voiceprint ID from the session ID. If user does not have a Voiceprint ID yet (which may be true for the first enrollment sample) it gets created and stored in database. Then the audio sample is used for enrollment. This process is repeated until the Voiceprint is fully trained which takes three correct audio samples.

**If voice biometrics would be the only way to log into your system and user is creating his account along with enrollment process, you would probably still have to maintain some registration session so that it is not hijacked by an attacker**. For example, if your API would accept only username with enrollment samples, after first sample is delivered and user gets created, an attacker could provide his own enrollment samples if he would know the username. Regular username/password registration does not have this vulnerability because it can be made with one request. This could be achieved with voice biometrics too by requiring all enrollment samples to be recorded before making the request, but it might cripple the usability since there is no way to be sure that all of them will be accepted by VoicePIN (some might be rejected due to distortion or wrong phrase utterance). By enrolling the Voiceprint one step at a time the user gets the fastest feedback when something goes wrong.

## Voice biometrics log in (verification)

Having the user registered, we can now easily create a session using his voice instead of password. **Since session ID is related neither with text password nor with the audio sample, the rest of the system (e.g. `SOME AUTHORIZED OPERATION`) may remain the same:**

[[images/integration_architecture/client_verification.png]]

### IVR system variation

Previous authentication schemes also fit well with other systems, where user cannot tamper with the client code. An IVR system, where user controls the flow of the dialog using his voice (ASR, Automatic Speech Recognition) or the phone's keypad (DTMF, Dual Tone Multi Frequency), could be a good example of that. On the previous diagrams, the IVR system could be placed where `User's PC` and `User's smartphone` are (`Any other device`, right?), which would make the existing public API ready for integration and unchanged for previously described types of clients. However, in some cases the back-end API might be instead private, making the session management unnecessary. Instead, once the user is verified, you may wish to store his identity in a dialog's session variable and use it throughout the rest of the dialog flow.

[[images/integration_architecture/ivr_verification.png]]

In the example above, a caller's phone number is mapped to Voiceprint ID, but you may also consider these alternatives:
* some other VoIP-related ID
* make the user type his ID using keypad
* ask user for his name using Automatic Speech Recognition  
These might be more suitable for users who use multiple phones or who share their phone numbers with the others.

**Enrollment via IVR system could be carried out similarly, although you may also want to first ensure that the legitimate user is on the phone**. For instance, you could require to provide a PIN code that is previously sent to user's e-mail. Otherwise, an attacker could enroll as another user (e.g. with a stolen phone) and log in effortlessly.