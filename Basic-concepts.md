### Speaker 
A person that provides his voice for biometric verification (usually an end-user).

### Speaker Model
Voice characteristics (a biometric statistical model of a Speaker's voice represented by a matrix of parameters created on the basis of enrollment recordings) of a particular Speaker in a particular environment. In order to maximize the verification accuracy, a Speaker may have multiple models for different devices, communication channels or types of audio compression that are used because all of these factors may have a significant influence on the recording by altering the real voice of a Speaker in a different ways.

### Channel
A predefined set of typical combinations of factors that may alter a Speakers voice in different ways (types of recording devices, communication channels or audio compression).

### Voiceprint
Speaker's voice characteristics, much like a Speaker Model, with the distinction that one Voiceprint may be used across different Channels. As an example you may consider having two environments in which you verify your Speakers to authorize access to the same system:
* an IVR–automated Interactive Voice Response system that a Speaker dials into from his private mobile phone
* a mobile application–software installed on Speakers private mobile phone

Even though in both scenarios each Speaker records his speech using the same physical device, due to different transmission protocols his voice may be altered in different ways (i.e. he may sound a little bit different due to GSM compression). In order to maximize the verification accuracy it would be best to use different Speaker Models which requires using a different Speaker Model identifier for each scenario. Instead, you may use the same Voiceprint identifier on both platforms but with a different hardcoded Channel on each one.

Each voiceprint may belong only to one Password Group, therefore allowing one Speaker to use two Phrases would require to create two Voiceprints in different Password Groups.

### Universal Background Model (UBM)
Biometric *Universal Background Model* which represents voice characteristics of a general (i.e. not a particular one) Speaker for a given phrase. It is built from a large data set of Speaker Models that may also (but do not have to) be the models of end-users. Depending on the variety of training data each UBM may work best with different types of Channels.  
  
A definition by [Douglas Reynolds of MIT Lincoln Laboratory](https://www.ll.mit.edu/mission/cybersec/publications/publication-files/full_papers/0802_Reynolds_Biometrics_UBM.pdf):
> A Universal Background Model (UBM) is a model used in a biometric verification system to represent general, person-independent feature characteristics to be compared against a model of person-specific feature characteristics when making an accept or reject decision. For example, in a speaker verification system, the UBM is a speaker-independent Gaussian Mixture Model (GMM) trained with speech samples from a large set of speakers to represent general speech characteristics. Using a speaker-specific GMM trained with speech samples from a particular enrolled speaker, a likelihood-ratio test for an unknown speech sample can be formed between the match score of the speaker-specific model and the UBM. The UBM may also be used when training the speaker-specific model by acting as a the prior model in MAP parameter estimation.

### Phrase
A short sentence recorded by a Speaker in order to have the voice characteristics extracted from it for biometric functionality.

### Password Group
Groups the Speakers that are using the same phrase with a unique set of settings (e.g. verification threshold, UBM, etc.). Depending on the UBM linked to a Password Group it may work best with different types of Channels.

### Playback Activity Detection (PAD)
Detection of a replay of previously recorded utterance of a Phrase.

## Input file format Type:

Only **WAVE** files are allowed

Sampling frequency: **8000 Hz**

Codec: linear **PCM** or **PCM-A** or **PCM-U**

Bit depth: **16 bit** (linear PCM) or **8 bit** (PCM-A/PCM-U) 

Channels: **1 (mono)**

Length: **~2-­5s**

## Creating the voiceprints

In order to carry out an operation with API VoicePIN for a given user, create his/her Voiceprint. To do so, call the **POST** method on the resource:
*/passwordGroups/{passwordGroupName}*

From now on the returned Voiceprint ID will indicate the Voiceprint of a given user in the database. Until the registration, the Voiceprint cannot however be used for verification of a given speaker.

Voiceprint is assigned to a given Password Group (**passwordGroupName** parameter) which means that it is linked to the phrase which will be used during the verification. To check the phrase connected with Password Group, call the **GET** method on the resource */passwordGroups* - in the response you will receive all Password Groups with connected phrases.


## Enrolling

Before a user can be verified, the system must "know" his/her voice. To do so, the existing Voiceprint must be registered (so called "enrollment") on the basis of at least 3 voice samples which contain the phrase that will be used for verification. If a recording is unclear or has a noise in the background, the system may request another recording to be provided. During the registration a unique voice model is created which will be assigned to a given Voiceprint ID. In addition some characteristic features of the recording are registered which will be used by the PAD system.

To carry out the registration, the **POST** method on the */voiceprints/{voiceprintId}/enrollments* resource at least 3 times; thus the VoicePIN system will be provided with the phrase correctly pronounced by the same person. The person to be registered should speak naturally. 

**enrollStatus** – system response that determines whether the recording was accepted or not; possible values:
  * SAMPLE_ACCEPTED – the recording is accepted,
  * SAMPLE_REJECTED – the recording contains an incorrect phrase or too much noise.

**trained** – information from the system returned after a sample was sent; determines whether a given Voiceprint is "trained" by appropriate number of samples.
  *	false – more samples are required,
  *	true – registration is successful.

The figure below shows a simplified diagram of system component integration during registration:

![Enroll process](https://cloud.githubusercontent.com/assets/15819858/11125262/45b87e2c-8969-11e5-9a5e-6ebb1da0acbc.png)

## Verifying

If a Voiceprint is registered ("trained"), a biometric identification can be carried out; to do so, call the **POST** method on the */voiceprint/{voiceprintId}/verifications* resource. This operation produces two values: score and decision which are described later in this document. These parameters can help to make a decision whether a given user should be authenticated, blocked or whether the verification attempt should be ignored.

**score** – the value returned by the system during the user verification. It represents the probability that the sample being verified and the statistical biometric model (Voiceprint) come from the same person. Higher values indicate higher reliability of the verification. The range of values depends on the phrase and the quality of system "training" – the better passphrase/training the higher scores will target users achieve. As standard, the score value for an attempt not being a Playback type attack ranges from <-50 to 100>.

**decision** – the system's decision related to a given verification which is made on the basis of values obtained from the signal processing engine and threshold values for a given Password Group; possible values:
  *	MATCH – the identity is confirmed,
  *	MISMATCH – no biometric match,
  *	FRAUD – the re-use of a given sample was detected,
  *	WRONG_PHRASE_SPOKEN – the phrase is different from the one used during the registration.

The figure below shows a simplified diagram of system component integration during verification:
![Verification process](https://cloud.githubusercontent.com/assets/15819858/11124756/cae4b8de-8966-11e5-8be2-7ba87707276c.png)

## Resetting the Voiceprint

By calling out the **DELETE** method on the */voiceprints/{voiceprintId}/enrollments* resource, the system enables resetting a given Voiceprint. Resetting the Voiceprint can be required if a given user has problems with logging in due to noisy environment or a significant and permanent change of a transmission channel. After resetting, the Voiceprint must be registered again (enrollment).

Contrary to the Voiceprint removal, resetting does not cause the information required for PAD system operation to be removed from the database upon the re-registration. 


## Removing the Voiceprint

To completely remove the information about specified Voiceprint from database, a **DELETE** method on resource */voiceprints/{voiceprintId}* should be called.

Contrary to resetting the Voiceprint, the method described here removes the information required for correct operation of PAD system in case of re-registration.
