# festival-check-ui

A small Compose app that walks a guest through pick, check and result, with the state held in one ViewModel.

## If it doesn't work

| Symptom | Likely cause |
|---|---|
| "no licence" in logcat | `face.license` is missing from `local.properties` |
| Build cannot find the SDK classes | the aar is not in `app/libs/` |
| Everything is rejected as not live | testing on an emulator or a photo of a screen; use a real phone and a real face |
| Slow or frozen UI | an engine call is running on the main thread; use `FaceEngine.worker` |
| Right person keeps failing | lighting, or an enrolment photo that is old or blurry. Face paint, glitter and hats are the whole point of a festival. Be ready for a higher manual rate. |

## Setup

The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`. You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`. Open the folder in Android Studio (Hedgehog or newer, JDK 17) and let Gradle sync. Use a physical device; liveness needs a real camera. Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## Notes

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

This app only does the face. For a full ID verification flow, take a look at https://github.com/faceonlive/idv-agent.
