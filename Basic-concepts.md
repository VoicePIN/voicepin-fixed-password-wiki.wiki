### Speaker 
A person that provides his voice for biometric verification (usually an end-user).

### Enrollment
Process of collecting audio samples from Speaker in order to create (train) his Speaker Model.

### Speaker Model
Voice characteristics (a biometric statistical model of a Speaker's voice represented by a matrix of parameters created on the basis of enrollment recordings) of a particular Speaker in a particular environment. In order to maximize the verification accuracy, a Speaker may have multiple models for different devices, communication channels or types of audio compression that are used because all of these factors may have a significant influence on the recording by altering the real voice of a Speaker in a different ways.

This is an internal concept and does not appear in the API at all. Instead, Voiceprints are present.

### Verification
Process of confirming an expected identity by checking an audio sample of a Speaker against his Speaker Model.

### Channel
A predefined set of typical combinations of factors that may alter a Speakers voice in different ways (types of recording devices, communication channels or audio compression).

### Voiceprint
Speaker's voice characteristics, much like a Speaker Model, with the distinction that one Voiceprint may be used across different Channels. As an example you may consider having two environments in which you verify your Speakers to authorize access to the same system:
* an IVR–automated Interactive Voice Response system that a Speaker dials into from his private mobile phone
* a mobile application–software installed on Speakers private mobile phone

Even though in both scenarios each Speaker records his speech using the same physical device, due to different transmission protocols his voice may be altered in different ways (i.e. he may sound a little bit different due to GSM compression). In order to maximize the verification accuracy it would be best to use different Speaker Models which would require using a different Speaker Model identifier for each scenario. Instead, you may use the same Voiceprint identifier on both platforms but with a different hardcoded Channel on each one.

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

### Adaptation
An automated process of recreating internal models when new input data is accessible. Adaptation can be split into two distinct operations:
* [Voiceprint](#voiceprint) Adaptation - recreation of [Speaker Model](#speaker-model) based on data from [verifications](#verification) of a particular [Speaker](#speaker).
* [Password Group](#password-group) Adaptation - recreation of [Universal Background Model](#universal-background-model-ubm) based on data from new [Speaker Models](#speaker-model) (i.e. when new speakers enroll).
