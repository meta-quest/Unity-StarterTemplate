# AGENTS.md

Guidance for AI coding agents helping a developer build a Meta Quest VR or MR app from this project.

## Project at a glance

- Unity 6000.3.13f1 (Unity 6.3 LTS) project. Target platform: Android (Meta Quest).
- XR: Unity OpenXR Plugin with the Meta Quest features. Do not add the deprecated Oculus XR Plugin (`com.unity.xr.oculus`).
- Meta XR SDK v210 packages in `Packages/manifest.json`, one per line at exact versions: Core, Interaction SDK (`com.meta.xr.sdk.interaction.ovr`, which brings in Interaction SDK Essentials), MR Utility Kit, Haptics, Platform, Audio (209.0.0) and Voice (85.0.1). Keep Core and the Interaction SDK (used by `StartScene`) and Audio (selected in the project's audio settings); remove the others if the app does not need them.
- Rendering: Universal Render Pipeline (URP).
- Start scene: `Assets/Scenes/StartScene.unity`, with a camera rig and hand and controller tracking. Build on it or replace it.

## Set up the tools

Run these once on the developer's machine:

- `metavr init`: installs the Meta agent skills and configures the Meta MCP servers for AI clients. `metavr skills update` keeps the skills current.
- `unity skill install <client>`: installs the Unity CLI skill into the developer's AI client.
- `metavr doctor`: reviews the developer setup and reports the detected software and paths.

## Unity CLI (`unity`)

- `unity open`: opens the project with the right Editor version.
- `unity status`: shows the running Unity Editors and whether each is ready for commands.
- With the Editor open, the `com.unity.pipeline` package lets the CLI drive it: `unity command` lists the available commands, `unity command <group>` lists one group's commands and their options, and `unity command <group> <name>` runs one, for example `unity command editor status`. `unity command script eval "<C# code>"` runs C# in the Editor, for example to inspect a scene or change a setting through Unity APIs.
- `unity test --mode EditMode` and `unity test --mode PlayMode`: run the project's tests in each mode. The template ships no tests.
- Builds: **Build And Run** in the Editor is the default path. For a command-line Quest build, save a Meta Quest build profile as an asset (**File > Build Profiles**) and run `unity build . --profile <profile name or path> -o <path>.apk`; `--target Android` alone does not apply the Meta Quest profile. Before the first build, switch the project to the Meta Quest platform (**File > Build Profiles > Meta Quest > Switch Platform**): a fresh copy opens on the Windows platform.

## Meta VR CLI (`metavr`)

- `metavr device list`: shows connected Quest headsets.
- `metavr app install <apk>` then `metavr app launch <package>`: installs and starts the app on the headset.
- `metavr log`: shows device logs. Check them after launching to catch errors and exceptions.
- `metavr capture screenshot -o <file>`: captures what the headset shows.
- `metavr docs search "<topic>"` and `metavr docs api-search`: search the Meta Quest developer docs and API references. Use them before guessing an API.
- `metavr perf capture`: records a Perfetto trace to investigate frame rate or memory problems.
- `metavr xrsim`: controls the Meta XR Simulator for testing without a headset.

## Development loop

1. Make the change: scripts and assets go in folders under `Assets/`.
2. Check the Unity console for compile errors before moving on.
3. Build the APK, install and launch it with `metavr`, then read `metavr log`.
4. Test on a headset often. Head, hands and controllers should still track after each change.

## Building VR and MR features

- Use the Meta XR SDK components before writing your own: the Interaction SDK for grabbing, poking and UI with hands and controllers; the MR Utility Kit for passthrough, scene understanding and spatial anchors in mixed reality; the Haptics, Audio and Voice SDKs for their areas.
- After adding a feature or a package, open **Edit > Project Settings > Meta XR** and fix the required and recommended issues the Project Setup Tool lists for Android.
- A fresh copy shows one Required issue with `StartScene` open: "MR Utility Kit recommends Scene Support to be set to Required". Leave it unless the app uses the MR Utility Kit's scene features; fixing it adds the spatial data and anchor permissions to the app. If the app does not need MR Utility Kit, removing the package also removes the issue. See the README.
- Recommend that the developer activates Meta XR Operator from the AI Tools panel (**Meta > AI Tools**), so you can observe and interact with the scene in Play Mode. Until then, a fresh copy on Windows shows the Recommended issue "Meta XR Operator is available but not activated". See the README.
- The Platform SDK adds two Recommended items (application ID, Data Use Checkup). Complete them only if the app uses the Platform SDK.
- When upgrading the Meta XR SDK, move all Meta XR packages to the versions of the same Meta XR All-in-One SDK release (some packages, such as Audio and Voice, can keep an older version number in a release).
- Keep the scenes the app needs in the build list (**File > Build Profiles**).

## Rules

- Never create or edit `.meta` files by hand, and never write GUIDs yourself. Let Unity create `.meta` files when it imports an asset.
- Change project settings through the Unity Editor or Unity APIs, not by editing the YAML files, unless the developer asks.
- Do not edit or commit `Library/`, `Temp/`, `Logs/`, `UserSettings/` or build output. `.gitignore` already excludes them.
- `Packages/packages-lock.json` is generated by Unity. Commit it, do not edit it by hand.

## Docs

- Meta Quest developer docs: https://developers.meta.com/horizon/
- Unity manual: https://docs.unity3d.com/
