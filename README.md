<p align="center">
  <a href="https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=DeepFake-Detection-SDK-Linux"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
  <a href="https://solutions.faceonlive.si/docs?utm_source=github&utm_medium=readme&utm_campaign=DeepFake-Detection-SDK-Linux#fl-linux"><b>Read the docs</b></a> ·
  <a href="https://huggingface.co/spaces/FaceOnLive/Deepfake-Detector"><b>Try the live demo</b></a> ·
  <a href="https://solutions.faceonlive.si/?utm_source=github&utm_medium=readme&utm_campaign=DeepFake-Detection-SDK-Linux"><b>Get a trial</b></a> ·
  <a href="https://faceonlive.com/contacts/?utm_source=github&utm_medium=readme&utm_campaign=DeepFake-Detection-SDK-Linux"><b>Talk to us</b></a>
</p>

# Deepfake Detection for ID Verification and eKYC: On-Premise Face Liveness SDK

**Stop AI-generated faces at onboarding.** Deepfake and synthetic selfies are now cheap to produce, and a verification flow that only checks "is there a face?" can be fooled. FaceOnLive's on-premise face liveness engine screens each selfie for printed photos, screen replays, 3D masks and deepfakes in a single call, on your own servers.

[![Hugging Face Spaces](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Spaces-blue)](https://huggingface.co/spaces/FaceOnLive/Deepfake-Detector)

## Try it in a minute

1. Open the **[Deepfake Detector demo on Hugging Face](https://huggingface.co/spaces/FaceOnLive/Deepfake-Detector)**.
2. Upload a real selfie, then an AI-generated face (for example from [thispersondoesnotexist.com](https://thispersondoesnotexist.com) or [generated.photos](https://generated.photos)).
3. Compare the verdicts. Test any verification solution this way, including your current one.

![Deepfake detection examples](https://user-images.githubusercontent.com/91896009/186431454-7c793824-35bf-43c9-b877-7a98b5af2f17.jpg)

## What it screens for

| Attack on a selfie check | Example |
|---|---|
| **Deepfake** | A synthetic or manipulated face submitted as a selfie |
| **Printed photo** | A photo of a person held up to the camera |
| **Screen replay** | A photo or video played on a phone or monitor |
| **3D mask** | A mask worn in front of the camera |

Detection is passive and single-image: the user takes one selfie, with no blinking, head turns or other challenges. You receive a Real / Spoof verdict with a score and set your own threshold.

## Where deepfake detection ships

Deepfake detection is part of the server-side face liveness engine and runs in the same call as the other liveness checks:

| Platform | Repository |
|---|---|
| Linux (server, Docker) | [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) |
| Windows (server) | [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows) |

On-device liveness SDKs are also available for [Android](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android) and [iOS](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-iOS); see each repository for its exact feature list.

## Use cases

- **eKYC and customer onboarding:** block synthetic identities at the selfie step
- **Banks, fintech and crypto exchanges:** reduce account-opening fraud
- **Remote hiring and gig platforms:** confirm a real person is applying
- **Age and access checks:** make sure the face in front of the camera is real
- **Any selfie-based login or re-verification flow**

## A layered approach works best

No single check stops every attack. A robust flow combines:

1. **Document liveness**, to reject fake, printed or screen-replayed IDs: [ID-Document-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux)
2. **Face liveness and deepfake detection**, to reject fake selfies: this page and the repositories above
3. **Face match** between the selfie and the ID portrait: [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux)
4. **Capture-side controls** and a manual review path for borderline scores

## FAQ

**What is deepfake detection in identity verification?**
It is the check that a face presented during verification is a real, live person and not an AI-generated or manipulated image. In eKYC it sits alongside liveness and anti-spoofing.

**Is it passive or active?**
Passive. One selfie is enough; the user does not have to blink or turn their head.

**Does it run offline?**
Yes. The engine runs on your own servers, so selfies are not sent to a third-party cloud.

**How do I test it against my own images?**
Use the [live demo](https://huggingface.co/spaces/FaceOnLive/Deepfake-Detector), or request a trial licence and run the SDK locally.

**Prefer an API to hosting it?**
See the [hosted API option](https://solutions.faceonlive.si/hosted-api?utm_source=github&utm_medium=readme&utm_campaign=DeepFake-Detection-SDK-Linux).

## Related repositories

| Need | Repository |
|---|---|
| Face liveness / anti-spoofing | [Face-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) |
| ID document liveness and forensics | [ID-Document-Liveness-Detection-SDK-Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux) |
| ID card, passport and driver licence OCR | [ID-Card-Passport-Recognition-SDK-Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) |
| Face recognition and 1:N search | [Face-Recognition-SDK-Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) |
| Identity verification for AI agents (MCP) | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) |

## Contact

[faceonlive.com](https://faceonlive.com/?utm_source=github&utm_medium=readme&utm_campaign=DeepFake-Detection-SDK-Linux) · [Hugging Face](https://huggingface.co/FaceOnLive) · contact@faceonlive.com
