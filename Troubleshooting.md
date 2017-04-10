Below you can find answers to the most common problems faced during first integration attempts, but you may also be interested in our non-technical, feature and security related [FAQ page](http://voicepin.com/faq/).

### I keep getting SAMPLE_REJECTED on subsequent enrollment attempts, even though the first one worked fine with the same data

This is caused by [[PAD (Playback Activity Detection)|Basic concepts#playback-activity-detection-pad]] which works both for enrollment and verification. It is best to provide **three different enrollment recordings** to maximize the voiceprint model quality, therefore using the same enrollment file three times will be rejected.

### I keep getting FRAUD on subsequent verification attempts, even though the first one worked fine with the same data

This is caused by [[PAD (Playback Activity Detection)|Basic concepts#playback-activity-detection-pad]] feature which works both for enrollment and verification. Every verification should be performed with a **unique recording (including the ones used for enrollment)** when PAD is turned on.