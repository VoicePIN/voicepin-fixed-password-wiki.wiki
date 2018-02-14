The main challenge of correctly integrating VoicePIN into your product is safety. It is extremely important that, whatever architecture you choose, **all authorization related decisions must be made outside of environment that is accessible for users** (i.e. not in JavaScript which is executed in client's browser, not in mobile applications which are executed on client's device, etc.). Consider the following, simple, yet terribly wrong architecture:

[[images/integration_architecture/bad_idea.png]]

Because the decision is made on the clients device, he may alter the code so that he may perform operations he is not authorized to. Moreover, since public API method corresponding to `yourClient.someAuthorizedOperation()` does not accept any security credentials it may be possible to call it outside of the application delivered to user. For this reason always remember to protect your public APIs like you would with normal username/password workflow (require username/password for every secure request or authenticate once with username/password and return secret session ID that will be required with every secure request).

# VoicePIN behind your back end

In this architecture VoicePIN acts somewhat like a password database and therefore must not be publicly accessible. This workflow is very similar to typical username/password approach making it very easy to understand. However, because in this case VoicePIN must not be publicly accessible and your backend must act as an intermediary between client (e.g. mobile or web application) and VoicePIN, it is necessary to duplicate some of VoicePIN's responsibilities such as accepting audio files and metadata (e.g. voiceprint ID) and passing them to VoicePIN. Look for other architecture models in this guide if you want a faster but more advanced integration.

The API base URL allowing to implement this architecture is https://api.voicepin.com/rest/v1/verifier.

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

# VoicePIN beside your back end (AVAILABLE SOON)

The biggest flaw of having VoicePIN *behind* your back end is the need to create a very similar API in order to handle your sessions in a secure manner. This problem can be addressed in another way which is harder to grasp but requires much less work. Client communicates directly with VoicePIN and uses secret tokens in order to prove the authenticity of exchanged data. This way your backend does not have to mimic the VoicePIN API and it is very easy to confirm that data was not tampered with on client's device. Most of the work can also be done using VoicePIN libraries.

**In this approach it is recommended to only make the public token-aware part of VoicePIN API publicly accessible. HTTPS protocol is mandatory.**

The *public* token-aware API base URL is https://api.voicepin.com/rest/v1/verifierToken/public and constitutes of the following operations:
* token-protected enrollment which accepts a voiceprint token
* token-protected enrollment status check which accepts a voiceprint token
* token-protected enrollment reset which accepts a voiceprint token
* token-protected verification which accepts a verification token and its results may be rechecked on the backend side to remove the risk of an attacker faking them

The *private* token-aware API base URL is https://api.voicepin.com/rest/v1/verifierToken/private and constitutes of the following operations:
* voiceprint token generation
* verification token generation
* verification token validation

## Voice biometrics registration (enrollment)

As in other cases during enrollment we assume that a session exists (i.e. user is logged in and must prove his identity with a session ID or in some other manner so that an attacker won't be able to perform any operations on behalf of another user).

[[images/integration_architecture/client_token_enrollment.png]]

Firstly, client requests your back end in order to obtain a voiceprint token. To prove his identity he presents his session ID (or username/password, etc.) which allows you to determine which user is sending a request. The user's voiceprint is looked up in your database (or created and assigned to this user in case it does not exist yet - i.e. during first enrollment step) and sent to VoicePIN in a voiceprint token creation request. The voiceprint token is returned back to client which then presents it to VoicePIN in an enrollment request. Without voiceprint token an attacker could perform enrollments of other speakers if he had known their voiceprint IDs.

The voiceprint token also allows you to use other operations on a particular voiceprint (e.g. checking enrollment status and resetting enrollment). Each voiceprint token may be used only once. The presented diagram shows only one step of the whole enrollment process which requires at least three recordings until the speaker model may be properly trained. Because a voiceprint token is for one-time use only, when submitting each new recording the whole path shown on the diagram should be repeated.

## Voice biometrics log in (verification)

[[images/integration_architecture/client_token_verification.png]]

Just like in enrollment, client needs a token in order to start verification. This time however it is a verification token. User presents his username which can be mapped to a voiceprint ID which will be related to the token on generation. Verification token is returned to client and passed alongside the recorded audio. You may want to skip checking the verification result data authenticity if the results are negative and present them to the user right away so that he may try again. Otherwise, client tries to create a session in your back end by presenting the verification token. The token is forwarded to VoicePIN's verification token validation and the same verification results that the client received are once again returned but with more details and in a safe manner which allows you to create user's session or reject the request.

**Because each verification needs a token obtained from your server and like in enrollment each may be used only once, you are free to develop any blocking policies on giving the verification tokens out to users who have too many verification attempts as they actually might be an attacker who tries to log into another user.**
