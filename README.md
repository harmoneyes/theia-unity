# HarmonEyes Unity SDK — Overview & Getting Started

## Overview

Find instructions here on installing the unity sdk: [Unity SDK Install](https://harmoneyes.com/developers/unity-sdk/unity-sdk-install/).

The HarmonEyes Unity SDK turns raw eye-tracking data from a supported headset or webcam into four real-time cognitive-state metrics: **Cognitive Load**, **Fatigue**, **Attention**, and **Mental Readiness**. The SDK is delivered as a Unity package that ships a native theia library, a C# wrapper, three platform sample scenes (Meta Quest Pro, HTC Vive Focus Vision, and a headset-free Mock playback), and editor scripts for inspector ergonomics.

## What it produces

| Metric | Levels | Cadence | Key payload fields |
|---|---|---|---|
| Cognitive Load | Low / Moderate / High | about once a second, after about 30 s of data | `level`, `confidence`, `level_duration_sec` |
| Fatigue | Alert / Somewhat Fatigued / Fatigued | after about 40 seconds of data, then about every 20 seconds | `level`, `confidence`, `level_duration_sec`, `ForecastText` |
| Attention | Narrow / Mod-Narrow / Neither / Mod-Broad / Broad | continuous | `level`, `label`, `composite_score`, `level_duration_sec` |
| Mental Readiness | Low / High | continuous, from the first Cognitive Load result | `Level`, `ReadinessPercentage` |

It also reports level changes, eye strain (Webcam tracker preset only) and, with **Theia Server Sync** on, interventions from the rules you manage in HarmonEyes.

See the [API Reference](https://harmoneyes.com/developers/unity-sdk/documentation/api-reference/) for the per-field type and range.

## Real-world use cases

- **Reading performance** — line-by-line attention tracking, comprehension monitoring, detecting reading-difficulty patterns.
- **Clinical diagnostics** — screening for Parkinson's, TBI, Lyme disease, MCI, MS via eye-movement biomarkers.
- **Visual search and driving** — monitoring attention, decision-making, situational awareness.
- **Biometric ID** — eye-movement signatures for real-time user authentication.
- **Developer testing** — user testing during app development.
- **Market research** — interface usability and user-behavior insight.

## Supported platforms

Unity 2022.3 LTS or Unity 6.0 LTS, building for:

| Platform | Notes |
|---|---|
| Windows x64 | Includes headsets connected to a PC. Needs the Microsoft Visual C++ Redistributable 2015–2022 (x64). |
| Android arm64 | Apps installed on a standalone headset: Meta Quest Pro and HTC Vive Focus Vision. Phones and tablets are not supported. |
| macOS (Apple silicon) | macOS 14 or later. |
| Linux x86_64 | glibc 2.35 or later, plus libcurl 4, OpenSSL 3 and CA certificates. |

The samples use TextMeshPro. Import its essential resources once per project: **Window > TextMeshPro > Import TMP Essential Resources**.

## Supported hardware

| Tracker | Native preset | Sample scene |
|---|---|---|
| Meta Quest Pro | Quest (72 Hz) | [Meta Quest Pro Sample](https://harmoneyes.com/developers/unity-sdk/meta-quest-pro-sample/) |
| HTC Vive Focus Vision | Quest preset (closest available match) | [HTC Vive Focus Vision Sample](https://harmoneyes.com/developers/unity-sdk/htc-vive-focus-sample/) |
| Pupil Labs Neon | PupilLabs (200 Hz) | Mock Tracker Sample (CSV playback) |
| Webcam-based desktop trackers | Webcam (30 Hz) | — |
| Ganzin | Ganzin (60 Hz) | — |

*To set up any eye tracker not listed, select the nearest lower Hz preset from this list.*

## Get an API key

A HarmonEyes API key is required. Contact [sales@harmoneyes.com](mailto:sales@harmoneyes.com) to obtain one. Enter its **API Key ID** and **API Key Secret** on the `AnalyzeEyeTrackingData` component in each sample scene.

On first start, the SDK uses the key to get a lease for the device, then renews it in the background. The first start needs a network connection, to get the lease and download the models. After that the SDK works offline until the lease expires.

**Keep the key safe.** Unity saves it in the scene or prefab, so keep scenes with real keys out of source control. It also ships inside the app you build, where anyone who has the app can extract it.

## Three ways to use the SDK

Pick whichever matches your situation.

| Path | When to use | See |
|---|---|---|
| Headset sample | You have a Meta Quest Pro or Vive Focus Vision and want a working scene out of the box. | [Meta Quest Pro Sample](https://harmoneyes.com/developers/unity-sdk/meta-quest-pro-sample/) / [HTC Vive Focus Vision Sample](https://harmoneyes.com/developers/unity-sdk/htc-vive-focus-sample/) |
| Headset-free Mock playback | You don't have a headset, or you want to test against a recorded CSV. | [Unity SDK Install](https://harmoneyes.com/developers/unity-sdk/unity-sdk-install/) → Mock Tracker section |
| Write a gaze data collection and submission script for your tracker | Your platform isn't covered by the bundled samples or has a more complex setup. | Manual Integration Overview (below) / [API Reference](https://harmoneyes.com/developers/unity-sdk/documentation/api-reference/) |

## Manual Integration Overview

A custom integration is three steps.

### 1. Initialise

- Add the `AnalyzeEyeTrackingData` component to a GameObject in your scene.
- Enter your API Key ID and API Key Secret in the **Device Lease** section of the component.
- Pick the Tracker preset that matches your hardware (or the closest sample-rate match, rounding down).

The component handles native SDK creation, the device lease, and session start automatically on `Start`. `AnalyzeEyeTrackingData.Instance.Status` is `Running` once the SDK has started. If it is `Error`, `LastError` says why.

### 2. Capture — submit one sample per tracker frame

Write a collector MonoBehaviour that reads your platform's eye data, builds a `Sample` via the factory, and submits it.

```csharp
using UnityEngine;
using HarmonEyes.EyeTracking.Common;

public class MyCollector : MonoBehaviour
{
    [SerializeField] private Camera headCamera;

    private long startNs;

    void Start()
    {
        long nowNs = System.DateTimeOffset.UtcNow.ToUnixTimeMilliseconds() * 1_000_000L;
        startNs = nowNs - (long)(Time.timeAsDouble * 1e9);
    }

    void FixedUpdate()
    {
        var analyze = AnalyzeEyeTrackingData.Instance;
        if (analyze == null || analyze.Status != SdkStatus.Running) return;

        // Capture time in Unix epoch nanoseconds, always increasing. Use your
        // tracker's own timestamp if it has one.
        long timestampNs = startNs + (long)(Time.timeAsDouble * 1e9);

        // Pull per-eye origin, orientation, and a blink decision
        // from your platform's API.
        Vector3    leftEyeOrigin       = /* head-local metres */ Vector3.zero;
        Quaternion leftEyeOrientation  = /* gaze rotation */ Quaternion.identity;
        Vector3    rightEyeOrigin      = Vector3.zero;
        Quaternion rightEyeOrientation = Quaternion.identity;
        bool       isBlinking          = /* your platform's blink criterion */ false;

        Sample s = GazeDataSampleFactory.CreateGazeSample(
            analyze.SessionId, timestampNs,
            leftEyeOrigin,  leftEyeOrientation,
            rightEyeOrigin, rightEyeOrientation,
            headCamera.fieldOfView,
            isBlinking);

        analyze.SubmitGazeSample(s);
    }
}
```

### 3. Process — read results

Two access patterns. Pick whichever fits your code.

**Polling** — read the latest payload on demand:

```csharp
var load = analyze.EyeTrackingAnalyzer.CurrentCognitiveLoad;
if (load != null) Debug.Log($"Cognitive load: {load.LevelName} (conf {load.confidence:F2})");
```

**Event-driven** — subscribe once, react to each new prediction:

```csharp
analyze.EyeTrackingAnalyzer.OnCognitiveLoadResult += load =>
    Debug.Log($"Cognitive load: {load.LevelName} (conf {load.confidence:F2})");
```

The four result properties and matching events are listed in the [API Reference](https://harmoneyes.com/developers/unity-sdk/documentation/api-reference/).

## Updating from the license-key package

Delete the existing `Assets/HarmonEyesSDK` folder before importing, then update your code:

| Previous package | This package |
|---|---|
| `LicenseKey` | API Key ID and API Key Secret |
| `EyeTrackingInitCompleted`, `LicenseKeyValidated` | `Status` and `LastError` |
| `MentalWorkloadData` | `CognitiveLoadData` |
| `OnMentalWorkloadResult` | `OnCognitiveLoadResult` |
| `CurrentMentalWorkload` | `CurrentCognitiveLoad` |
| `GetLicenseInfo()` | `GetLeaseInfo()` |
| `FeatureVersion()` | `Version()` |
| Four fatigue levels | Three: Alert, Somewhat Fatigued, Fatigued |

## Where to go next

| Goal | Link |
|---|---|
| Install the SDK and run the headset-free Mock sample | [Unity SDK Install](https://harmoneyes.com/developers/unity-sdk/unity-sdk-install/) |
| Run the Meta Quest Pro sample | [Meta Quest Pro Sample](https://harmoneyes.com/developers/unity-sdk/meta-quest-pro-sample/) |
| Run the Vive Focus Vision sample | [HTC Vive Focus Vision Sample](https://harmoneyes.com/developers/unity-sdk/htc-vive-focus-sample/) |
| Full public-API reference (components, factory, results, events, native wrappers) | [API Reference](https://harmoneyes.com/developers/unity-sdk/documentation/api-reference/) |
| Watch the Unity SDK demo video | [Unity SDK Demo Video](https://harmoneyes.com/developers/unity-sdk/unity-sdk-demo-video/) |
