# The features listed below do not meet your requirements?

Maybe you will be interested in our another product, **VoicePIN Flow (Text-Independent, fluent speech biometric verification)**. Currently it does not have a public Wiki but do not hesitate to ask about it by e-mailing [support@voicepin.com](mailto:support@voicepin.com).

# VoicePIN features

## Short, static Phrase

Each [Speaker](Basic-concepts#speaker) verifies with a short [Phrase](Basic-concepts#phrase) that is known beforehand (i.e. it is NOT dynamically generated like in Captcha). Based on our experience and analysis of similar products this approach is actually a more safer way to verify your users then a short, dynamic phrase. You may choose any phrase you want, but in order for it to be functional you will first need to collect a large data set of recordings with that exact phrase that will serve as input for the creation of a [Universal Background Model](Basic-concepts#universal-background-model-ubm). You may also count on our experience and let us prepare the data for you. There are many phrases already available to get started right away too, for example:
* _Verify me with my VoicePIN_ (English)
* _Verify me by the way I speak_ (English)
* _Używam mojego głosu jako klucza_ (Polish)
* _Mi voz es mi contrasena, verificar ahora_ (Spanish)
* _Minha voz confirma o meu acesso_ (Portuguese)
* _비밀번호는 내 목소리입니다_ (Korean)
* _請為我進行身分確認_ (Chinese)

## Language independence

VoicePIN can use a [Phrase](Basic-concepts#phrase) in any language, even a fictional one.

## Checking of audio quality

If a [Speaker](Basic-concepts#speaker) would [enroll](Basic-concepts#enrollment) with recordings of bad quality he could have many issues with getting [verified](Basic-concepts#verification) later on. Moreover, such recordings could make it impossible to extract correct voice characteristics of the Speaker, which could result in a successful fraud. In order to protect from such possibilities, VoicePIN checks the audio for distortion and any unwanted noise.

## Checking lexical correctness of spoken [Phrase](Basic-concepts#phrase)

VoicePIN is shipped with its own tool — called LexMatch — that is able to check whether a correct [Phrase](Basic-concepts#phrase) was spoken. With it you gain the following benefits:
* Frauds are more difficult for an attacker – it is harder to obtain a recording of an exact phrase that any other utterance.
* You don't have to invest into an additional Automatic Speech Recognition system. Moreover, LexMatch is language independent, whereas ASR systems are usually licensed for each language individually, making it even more expensive and forcing you to perform maintenance work with every addition of a new language.

## Multichannel support

Every voice biometrics verification system's usability is influenced by the change of external factors like the recording device, audio compression, and so on.

As an example you may consider having two environments in which you verify your [Speakers](Basic-concepts#speaker) in order to authorize access to the same system:
* an IVR – automated Interactive Voice Response system that a Speaker dials into from his private mobile phone
* a mobile application – software installed on Speakers private mobile phone

Even though in this particular scenario each Speaker records his speech using the same physical device, due to different transmission protocols his voice may be altered in different ways (i.e. he may sound a little bit different due to GSM compression). In order to maximize the verification accuracy it would be best to use different [Speaker Models](Basic-concepts#speaker-model) which would require using a different Speaker Model identifier for each scenario. Instead, with VoicePIN you may use the same [Voiceprint](Basic-concepts#voiceprint) identifier on both platforms, but with a different hardcoded [Channel](Basic-concepts#channel) value on each one.

## Automatic adaptation to new data

VoicePIN can use the verification and enrollment data to maintain or even improve its accuracy over time:
* [Universal Background Models](Basic-concepts#universal-background-model-ubm) are automatically rebuilt when new speakers enroll – the larger it is, the better it works.
* [Voiceprints](Basic-concepts#voiceprint) are automatically re-enrolled when speaker verifies and achieves a high verification score, which improves a long term accuracy even when speaker's voice would gradually change (e.g. due to aging) or when he would start to use a different recording device.

## Playback Activity Detection

One of the main concerns of using voice biometrics is the possibility of replaying a recording of another user. In order to prevent from such attacks, VoicePIN includes the following features:
* Every [verification](Basic-concepts#verification) and [enrollment](Basic-concepts#enrollment) stores a Playback-Hash in order to compare it against recordings of subsequent operations, meaning the same recording can't be reused. This algorithm is also resilient against sound file modifications.
* [Checking of audio quality](#checking-of-audio-quality) has the additional benefit of rejecting playback attempts as their quality is significantly degraded by recording out of hiding, which often implicates a greater distance of the recording device.
* [Checking the phrase that was spoken](#checking-lexical-correctness-of-spoken-phrase) also helps to protect from these attacks as it is much harder to obtain a recording of the exact phrase used for verification than any other utterance of a particular [Speaker](Basic-concepts#speaker).

## No need to store sensitive data

While VoicePIN does allow you to store the recordings for your convenience, it is not necessary at all and can be safely switched off. **None of the features described here rely directly on the past recordings sent to VoicePIN.** Every operation results in saving VoicePIN's own internal representation of voice characteristics, that is specific to the operations they will be used in. For example [verification](Basic-concepts#verification) stores the data extracted from a recording that will be used in [Adaptation](Basic-concepts#adaptation) in a different form than the data that will be used in [Playback Activity Detection](Basic-concepts#playback-activity-detection-pad). Even if an attacker would gain access to this information, it would not enable him to reconstruct the original recording.