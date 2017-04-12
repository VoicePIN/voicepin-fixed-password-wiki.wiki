# The features listed below do not meet your requirements?

Maybe you will be interested in our another product, **VoicePIN Flow (Text-Independent, fluent speech biometric verification)**. Currently it does not have a public Wiki but do not hesitate to ask about it by e-mailing [support@voicepin.com](mailto:support@voicepin.com).

# VoicePIN features

## Short, static Phrase

Each [Speaker](Basic-concepts#speaker) verifies with a short [Phrase](Basic-concepts#phrase) that is known beforehand (i.e. it is NOT dynamically generated like in Captcha). Based on our experience and analysis of similar products this approach is actually a more safer way to verify your users then a short, dynamic phrase. You may choose any phrase you want, but in order for it to be functional you will first need to collect a large data set of recordings with that exact phrase that will serve as input for the creation of [Universal Background Model](Basic-concepts#universal-background-model-ubm). You may also count on our experience and let us prepare the data for you. There are many phrases already available to get started right away too, like:
* _Verify me with my VoicePIN_ (English)
* _Verify me by the way I speak_ (English)
* _Używam mojego głosu jako klucza_ (Polish)
* _Mi voz es mi contrasena, verificar ahora_ (Spanish)
* _Minha voz confirma o meu acesso_ (Portuguese)
* _비밀번호는 내 목소리입니다_ (Korean)
* _請為我進行身分確認_ (Chinese)

## Checking of audio quality

If a [Speaker](Basic-concepts#speaker) would [enroll](Basic-concepts#enrollment) with recordings of bad quality he could have many issues with getting [verified](Basic-concepts#verification) later on. Moreover, such recordings could make it impossible to extract correct voice characteristics of the Speaker which could result in a successful fraud. In order to protect from such possibilities VoicePIN checks the audio for distortion and any unwanted noise.

## Checking lexical correctness of spoken [Phrase](Basic-concepts#phrase)

Because VoicePIN checks whether a correct [Phrase](Basic-concepts#phrase) was spoken you gain the following benefits:
* Frauds are more difficult for an attacker – it is harder to obtain a recording of an exact phrase that any other utterance.
* You don't have to invest into an additional Automatic Speech Recognition system. Moreover, our solution is language independent, whereas ASR are usually licensed for each language individually, making it even more expensive and forcing you to perform maintenance work with every additional language added.

## Automatic adaptation to new data

VoicePIN can use the verification and enrollment data to maintain or even improve its accuracy over time:
* [Universal Background Models](Basic-concepts#universal-background-model-ubm) are automatically rebuilt when new speakers enroll – the larger it is, the better it works.
* [Voiceprints](Basic-concepts#voiceprint) are automatically re-enrolled when speaker verifies and achieves a high verification score, which improves a long term accuracy even when speaker's voice would gradually change (e.g. due to aging) or when he would start to use a different recording device.

## Playback Activity Detection


## No need to store sensitive data