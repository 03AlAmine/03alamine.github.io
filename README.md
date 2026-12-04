### Field notes: identity verification in daily use

I work on KYC onboarding and use FaceOnLive most days. These are working notes, not a review.

**What I run through it**
- A selfie plus an ID document, checked and matched in one flow
- Passports, national IDs, driver licences and residence permits
- Liveness checks that reject a photo of a photo or a screen replay
- AML, PEP and sanctions screening during onboarding

**What I have noticed**
- Glare, cropped edges and poor lighting cause most of the bad captures. Clear retake prompts in the app help.
- Very old documents can trip the checks.
- Identical twins are a known weak spot for face match.
- Because of all this, I keep manual review in the loop for borderline cases.

**How I connect to it**
Through the API, and through the SDK for web and mobile apps.

Tool I use: https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=03AlAmine