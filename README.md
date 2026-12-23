# Meta Quest Unity VR Template

A Unity project that is already set up for Meta Quest development: it builds and runs on a Quest as is. The Meta Project Setup Tool fixes are applied, and the few items it still lists depend on the features your app uses (see [Make it yours](#make-it-yours) and [Known Project Setup Tool issue](#known-project-setup-tool-issue-mr-utility-kit-scene-support)).

This template replaces the project creation steps in [Create a new Unity project](https://developers.meta.com/horizon/documentation/unity/unity-project-setup/#create-a-new-unity-project) from the Meta Horizon developer docs. It still shows one Required Project Setup Tool item, described in [Known Project Setup Tool issue](#known-project-setup-tool-issue-mr-utility-kit-scene-support). After you open it, continue with [Optional setup](https://developers.meta.com/horizon/documentation/unity/unity-project-setup/#optional-setup) on the same page for app-specific configuration, such as a Platform SDK app ID, and skip the packages this template already includes.

## Versions

This version of the template was created and tested with:

| Component | Version |
| --- | --- |
| Unity | 6000.3.13f1 (Unity 6.3 LTS) |
| Meta XR SDK | v210 |
| Meta XR Core SDK (`com.meta.xr.sdk.core`) | 210.0.0 |
| Meta XR Interaction SDK Essentials (`com.meta.xr.sdk.interaction`, a dependency of the Interaction SDK) | 210.0.0 |
| Meta XR Interaction SDK (`com.meta.xr.sdk.interaction.ovr`) | 210.0.0 |
| Meta MR Utility Kit (`com.meta.xr.mrutilitykit`) | 210.0.0 |
| Meta XR Haptics SDK (`com.meta.xr.sdk.haptics`) | 210.0.0 |
| Meta XR Platform SDK (`com.meta.xr.sdk.platform`) | 210.0.0 |
| Meta XR Audio SDK (`com.meta.xr.sdk.audio`) | 209.0.0 |
| Meta Voice SDK (`com.meta.xr.sdk.voice`) | 85.0.1 |
| Unity OpenXR Plugin (`com.unity.xr.openxr`) | 1.17.1 |
| Universal Render Pipeline (`com.unity.render-pipelines.universal`) | 17.3.0 |

These are the package versions of the Meta XR All-in-One SDK v210: the Audio SDK stays on 209.0.0 and the Voice SDK on 85.0.1 in that release. Each Meta SDK package except Interaction SDK Essentials is listed on its own line in `Packages/manifest.json`, so you can remove the ones you do not need. Keep Core and the Interaction SDK, which `StartScene` uses, and the Audio SDK, which the project's audio settings use. Every release of this template is tagged with the Meta XR SDK version it targets.

## What is set up

- XR: Unity OpenXR Plugin with the Meta XR feature enabled for Android and Standalone.
- Rendering: Universal Render Pipeline (URP).
- Android and Meta Quest: build settings for Quest, ASTC texture compression.
- Meta Project Setup Tool: all required and recommended fixes applied, except the MR Utility Kit Scene Support item described in [Known Project Setup Tool issue](#known-project-setup-tool-issue-mr-utility-kit-scene-support), and the Platform SDK and Meta XR Operator items described in [Make it yours](#make-it-yours).
- Scene: `Assets/Scenes/StartScene.unity`, with an `OVRCameraRig` GameObject, hand and controller tracking, and the Interaction SDK set up so you can pick up a cube and a sphere. Shadows are tuned to look good in this scene. It is in the build list.
- AI agents: an `AGENTS.md` file and the `com.unity.pipeline` package, so the Unity CLI and coding agents can work with the open Editor. See [AGENTS.md](AGENTS.md) for how AI coding agents should work with this project.

## Requirements

- Unity Hub and Unity 6000.3.13f1 or a newer 6000.3 patch, with Android Build Support (OpenJDK, Android SDK and NDK tools).
- Git 2.28 or later, to initialize a repository from the ZIP or clone the project.
- A Meta Quest headset with developer mode enabled, connected over USB.

## Get started

1. Create your copy of the project. Pick one:
   - **A fresh repo with only this version (recommended):** download the [v210.0.0 ZIP](https://github.com/meta-quest/Unity-StarterTemplate/archive/refs/tags/v210.0.0.zip), extract it, rename the extracted folder (for example to `MyQuestGame`), and run in that folder:

     ```
     git init -b main
     git add -A
     git commit -m "Unity Meta Quest project from template SDK 210"
     ```

   - On GitHub, click **Use this template** ([direct link](https://github.com/meta-quest/Unity-StarterTemplate/generate)) to create your own repository, then clone your new repository to your computer. It starts from the latest `main`, not from a release tag.
   - Clone this repository to get the full history: `git clone --branch v210.0.0 https://github.com/meta-quest/Unity-StarterTemplate.git MyQuestGame`. When you clone a release tag, run `git switch -c <branch>` before your first commit.
   - With the [Unity CLI](https://unity.com/blog/meet-the-unity-cli): `unity projects clone https://github.com/meta-quest/Unity-StarterTemplate.git --ref v210.0.0 --output-dir MyQuestGame`.

   `v210.0.0` is this release's tag. Without it, you get the latest version on `main`.
2. If the project is not already listed in Unity Hub, click **Add > Add project from disk** and select the project folder.
3. Before the first open, in Unity Hub select the Unity 6000.3 editor for the project and set its platform to **Android**, then open it. The first open imports all packages and can take several minutes.
4. Open `Assets/Scenes/StartScene.unity`.
5. Open **File > Build Profiles**, select **Meta Quest**, and click **Switch Platform**.
6. In **Edit > Project Settings > Player**, set **Company Name** and **Product Name**. Under **Android > Other Settings > Identification**, enable **Override Default Package Name** and enter a unique package name, such as `com.example.myquestgame`, so your app does not replace another app made from this template.
7. Connect your Quest over USB and accept the USB debugging prompt in the headset if it appears. In **File > Build Profiles**, select your headset under **Run Device**, then click **Build And Run**.

## Make it yours

- If you use the Meta Platform SDK, complete its two recommended Project Setup Tool items (application ID and Data Use Checkup).
- Your project gets its own project IDs on first open. The Project Setup Tool then shows an optional item saying your settings do not match the Android Manifest file: the manifest does not have your project's new telemetry ID (`com.oculus.telemetry.project_guid`) yet. Click **Apply**, then **Overwrite**, to add it.
- We recommend activating Meta XR Operator from the AI Tools panel (**Meta > AI Tools**), so AI agents can observe and interact with your scene in Play Mode. Until you do, the Project Setup Tool shows the recommended item "Meta XR Operator is available but not activated" on Windows.

## Known Project Setup Tool issue: MR Utility Kit Scene Support

With `StartScene` open, the Project Setup Tool shows one Required issue: "MR Utility Kit recommends Scene Support to be set to Required". The template keeps the MR Utility Kit so you can take the project toward VR or mixed reality, and leaves Scene Support off so a VR app does not ask for permissions it does not need.

- **Building a VR app that does not use the MR Utility Kit:** you can ignore this issue, or remove `com.meta.xr.mrutilitykit` from `Packages/manifest.json` to make it go away.
- **Building an app that uses the MR Utility Kit's scene features:** click **Fix** for this issue in **Edit > Project Settings > Meta XR**, or set **Scene Support** to **Supported** or **Required** yourself under **Quest Features > General**, on `Assets/Oculus/OculusProjectConfig` or on the **OVRManager** component of the `OVRCameraRig` in `StartScene` (both edit the same project setting). This adds the spatial data and spatial anchor permissions to your app's Android manifest.

## Opening in a newer Unity version

You can open the project in a newer Unity 6000.3 patch. Unity may update some of its own packages on first open. The Meta XR package versions stay pinned in `Packages/manifest.json`.

## Updating the Meta XR SDK

Move all the Meta XR packages in `Packages/manifest.json` to the versions of the same Meta XR All-in-One SDK release. Some packages, such as the Audio and Voice SDKs, can keep an older version number in a release. To start a new project on a newer SDK, use that release's tag of this template.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for our code of conduct. Report problems and suggestions in [GitHub Issues](https://github.com/meta-quest/Unity-StarterTemplate/issues).

## License

This template is licensed under the [0BSD license](LICENSE). The Meta SDK packages it uses are covered by their own licenses.
