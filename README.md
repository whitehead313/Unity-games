# HuniePop iOS Port

A native iOS port of HuniePop, rebuilt from the PC Unity build and finished on **December 27, 2026**.

The final build runs fullscreen on iPhone with no black side bars, no stretched background or HUD, touch input, dialog/options, and the bubble/match gameplay working.

> This README documents the porting work. It does **not** contain the game, an IPA, extracted game assets, private storage links, credentials, or secret values.

## Final result

- Native iOS build produced through GitHub Actions
- Unity IL2CPP build for iPhone
- Fullscreen landscape presentation
- No black bars on the sides
- Backgrounds cover the screen without distortion
- HUD and panels keep their original proportions
- Gameplay rendered at 80% of screen height so it does not feel too zoomed in
- Touch controls through Unity's touch-as-mouse input
- Hidden keyboard/gamepad polling removed
- Custom HuniePop app icon
- Dialog, options, and bubble/match gameplay confirmed on device

## Why this was not a simple conversion

The supplied PC version was a cooked Unity 4-era build, not a Ren'Py game and not a Unity project that could simply be opened and exported for iOS.

iOS also cannot use the PC build's Mono/JIT approach. The game had to be reconstructed into a Unity project, repaired for a modern Unity version, and rebuilt with IL2CPP.

The route was:

1. Inspect the supplied PC files and identify the engine/build layout.
2. Reconstruct a Unity project with AssetRipper.
3. Install Unity 2022.3.62f2 LTS and iOS Build Support on a macOS GitHub Actions runner.
4. Repair decompiled Unity 4-era scripts for Unity 2022.3 and C# 9.
5. Recover ScriptableObject data that AssetRipper exported as empty shells.
6. Fix iOS launch, signing, rendering, shader, dialog, input, and fullscreen-fit problems.
7. Build the Xcode project, package an unsigned IPA, and test every major stage on a real iPhone.

## The hard problems

### 1. Reconstructing the Unity project

AssetRipper exported the project, but the result was not immediately buildable. The workflow had to fix legacy Unity APIs and decompiler output, including:

- Boo/UnityScript namespace references
- Removed `.camera`, `.renderer`, `.collider`, `.audio`, and `.rigidbody` shortcuts
- Duplicate assembly attributes
- Removed WebPlayer-era APIs
- C# struct syntax that Unity 2022.3 does not support
- Scope-sensitive camera-variable handling so legitimate variables were not rewritten incorrectly

### 2. Getting the IPA to launch

The first IPA built successfully but crashed immediately on the phone.

Logs eventually proved two separate launch layers:

- `UnityFramework` was not being signed correctly by a deep-signing pass, so the workflow switched to explicit inside-out ad-hoc signing and verified the framework signature.
- Unity 2022.3.62f2 did not adopt the UIScene lifecycle required by the newer iOS SDK, so UIKit stopped the app inside `UIApplicationMain` before the app delegate ran. The workflow added the scene manifest, scene delegate, window attachment, and lifecycle forwarding.

After that, the game reached the Unity logo and managed code.

### 3. Fixing the black screen

The title logic was running, but the PC render chain did not present correctly on iPhone. The original design rendered through a render texture and a presentation quad.

The port bypassed that chain and rendered the main camera directly to the screen. That exposed a large overlay covering the design area, which then had to be identified and disabled without removing legitimate backgrounds.

### 4. Repairing dummy shaders

The game eventually appeared, but it was uniformly dark and character sprites were garbled.

The cause was not gamma, texture size, mipmaps, or material color. AssetRipper had exported key tk2d/font shaders as dummy opaque Lambert shaders. They ignored vertex color and texture alpha, so the scene was lit only by weak ambient light and atlas fragments showed where alpha should have cut them out.

The workflow replaced those dummy shaders in place, preserving their names and GUIDs, with unlit alpha-blended shaders. Depth-mask dummies were replaced separately with color-mask/depth-write behavior.

That restored full brightness and clean character sprites.

### 5. Recovering the missing dialog data

The bar scene loaded, but no dialog or options appeared.

Device logs proved all 379 dialog definitions had `id=0` and `steps=0`. AssetRipper had exported every dialog ScriptableObject as an empty shell containing only its script reference and name. The actual serialized fields were missing because typetrees were not stored in the original asset files.

The recovery step:

- Parsed the original PC serialized files with UnityPy
- Generated typetrees from the original Managed DLLs with TypeTreeGeneratorAPI
- Decoded 4,481 of 4,589 MonoBehaviours
- Resolved object references across serialized files
- Converted recovered fields back into Unity YAML
- Injected them into the empty exported assets
- Sanitized invalid surrogate characters in recovered text
- Failed loudly if the intro dialog was still empty

The final recovery restored 334 dialog assets and 1,423 dialog steps. The intro scene alone recovered 33 steps. After that, dialog, options, and the bubble game worked on device.

### 6. Making it sit perfectly on the phone

The first playable version was pillarboxed. Fullscreen polish then went through several device-tested passes:

- Expand the camera instead of cropping the game
- Add the HuniePop app icon
- Re-center filled backgrounds so offscreen staging is not exposed
- Hide staged objects outside the design area until they slide into view
- Zoom gameplay out to 80% of screen height
- Stop backgrounds and HUD elements from stretching wide
- Uniformly cover-scale only true backgrounds
- Leave HUD bars and panels at their original proportions

The final result is fullscreen with sharp backgrounds, no black bars, and no distorted characters or UI.

## Single-file showcase

This README contains the full project story, version timeline, and technical notes in one file, so it can be uploaded by itself.

The sanitized final workflow is not embedded here. A real rebuild would require your own legally obtained PC game files, private storage for game-data-bearing outputs, a Unity license available to the runner, repository secrets, a compatible macOS runner with Xcode, and on-device testing.

Do not put game files, IPAs, credentials, or private download links in a public repository.

## Known caveat

The port was declared finished after device testing. One latent data issue remains documented: 45 Query dialog scenes were still empty in the recovered data. If a Query interaction ever stalls, that is the first layer to investigate.

## Status

**Finished — v45, December 27, 2026.**

---

## Version Timeline

The port took 45 workflow versions. Each version was driven by a build log, a device log, or a screenshot from the phone.

### v1–v3: Reconstruction

- **v1:** Probed the supplied PC files and attempted AssetRipper reconstruction. Failed because the macOS AssetRipper download was a `.tar.xz` archive, not a zip.
- **v2:** Fixed archive extraction and moved logs to private storage. AssetRipper still produced no `Assets` folder.
- **v3:** Fixed the AssetRipper API request format. Reconstruction succeeded and produced the Unity project used by later builds.

### v4–v6: Unity on the runner

- **v4:** Installed Unity 2022.3.62f2 LTS and iOS Build Support. A broken-pipe failure caused a duplicate install attempt.
- **v5:** Made installation single-pass and idempotent, but searched for the iOS module in the wrong location.
- **v6:** Found the correct iOS module path and completed Unity license activation through repository secrets.

### v7–v14: Compile repairs

- **v7:** Removed Boo/UnityScript references and mapped legacy types.
- **v8:** Removed duplicate exported assembly attributes.
- **v9:** Replaced removed `.camera` shortcuts and added reflection compatibility stubs.
- **v10:** Handled bare inherited `camera` references and `camera.hdr`.
- **v11:** Made camera rewriting scope-aware and audited legacy Unity APIs across the scripts.
- **v12:** Fixed renderer/collider/audio/rigidbody shortcuts and other removed APIs.
- **v13:** Corrected a false rewrite of legitimate `RaycastHit.collider` usage.
- **v14:** Fixed tk2d touch struct initialization for C# 9. Unity compiled cleanly; Xcode then rejected the old iOS deployment target.

### v15–v19: First IPA and launch crashes

- **v15:** Raised the deployment target to iOS 15 and produced the first IPA. It crashed instantly on device.
- **v16:** Added diagnostics and attempted deep signing, but `UnityFramework` remained unsigned.
- **v17:** Switched to explicit inside-out signing. A workflow typo broke one diagnostic script.
- **v18:** Fixed the typo and proved `UnityFramework` was ad-hoc signed and loadable.
- **v19:** Added native crash, signal, stdout, and lifecycle logging. Logs proved the app died inside `UIApplicationMain` before the delegate ran.

### v20–v21: UIScene lifecycle

- **v20:** Added the UIScene manifest, scene delegate, window attachment, and lifecycle forwarding. A validator pipe bug caused a false failure.
- **v21:** Fixed the validator. The game reached the Unity logo and managed code, then black-screened during initialization.

### v22–v25: Initialization and direct rendering

- **v22:** Changed duplicate-prone dictionary `Add` calls in data classes to indexer assignment.
- **v23:** Guarded subsystem initialization and printed the relevant source into the build log.
- **v24:** Found the exact camera failure: the game filtered `Screen.resolutions` to 4:3 entries, the iPhone resolution was removed, and the resulting empty list was indexed at `-1`. Supplied a synthetic 1200×900 design resolution and neutralized PC resolution changes.
- **v25:** Bypassed the PC render-texture presentation chain and rendered the main camera directly to the screen. Title art appeared around a black rectangle covering the design area.

### v26–v28: Overlay, pillarbox, darkness

- **v26:** Disabled large overlays, but the first rule also removed legitimate backgrounds and missed the tint overlay.
- **v27:** Restricted overlay removal to named overlay/tint/flash objects and pillarboxed the camera to exact 1200×900.
- **v28:** Tested gamma, texture-size, mipmap, material-color, and wrap/filter theories. Device logs proved those layers were not the cause.

### v29–v32: Dummy shaders

- **v29:** Added a replacement unlit shader, but a workflow variable bug stopped the build.
- **v30:** Fixed the workflow bug and excluded depth shaders from the runtime swap. The replacement shader was stripped because nothing referenced it.
- **v31:** Replaced dummy tk2d/font shaders in place with unlit alpha-blended shaders. Another workflow environment bug stopped the build before Unity ran.
- **v32:** Fixed the environment bug. The title and bar scene became full-bright, and character sprites were clean.

### v33–v36: Dialog stall

- **v33:** Logged dialog definitions, lookup misses, window state, and taps. All dialog definitions had collapsed IDs, but lookup was not the stall.
- **v34:** Removed hidden keyboard/gamepad polling while keeping touch-as-mouse. A duplicate serializable attribute broke compilation.
- **v35:** Fixed attribute detection. Device logs proved all 379 dialog definitions had `id=0` and `steps=0`.
- **v36:** Tried recovering dialog data from embedded JSON. Logs proved there was no JSON payload to recover.

### v37–v41: ScriptableObject recovery

- **v37:** Proved AssetRipper had exported dialog assets as empty shells and attempted recovery from the original PC files. Only 7 MonoBehaviours parsed because typetrees were missing.
- **v38:** Generated typetrees from the original Managed DLLs. Recovery decoded the intro dialog with 33 steps, but a class-count assertion false-fired.
- **v39:** Added structural dialog counting and a second recovery pass. 331 dialog assets recovered; 48 Query scenes remained empty.
- **v40:** Retried failed MonoBehaviour reads and classified empty assets. Recovery worked, but invalid surrogate characters broke an asset write.
- **v41:** Sanitized recovered strings and guarded each asset write. Dialog, options, and bubble/match gameplay were confirmed working on device.

### v42–v45: Fullscreen polish

- **v42:** Expanded the camera to fullscreen, filled side space with backgrounds, hid offscreen staging, and added the HuniePop app icon.
- **v43:** Fixed background anchoring so filled backgrounds centered correctly instead of leaving an exposed strip.
- **v44:** Zoomed the design out to 80% of screen height. Gameplay felt better, but backgrounds and HUD stretched wide.
- **v45:** Uniformly cover-scaled only true backgrounds and left HUD/panels unscaled. Fullscreen, sharp, no black bars, and no stretch.

### Final status

**v45 — officially finished on December 27, 2026.**

---

## Technical Notes

### Build architecture

The final workflow performs the whole port build on a macOS runner:

1. Download the reconstructed Unity project from private storage.
2. Download the original PC files from private storage for data recovery.
3. Recover empty ScriptableObject data from the original serialized files.
4. Install Unity 2022.3.62f2 LTS and iOS Build Support.
5. Activate Unity through repository secrets.
6. Apply compile and runtime compatibility fixes to the reconstructed project.
7. Build an IL2CPP Xcode project.
8. Build and ad-hoc sign the iOS app inside-out.
9. Package the IPA.
10. Upload the IPA and logs to private storage.

The workflow fails loudly when expected output is missing. A green workflow alone was never treated as proof that the IPA worked; device logs and screenshots decided each stage.

### Why IL2CPP was required

The PC build was a cooked Unity build using Mono-era assemblies. iOS does not allow the same JIT execution model, so copying the PC build into an iOS shell was not a viable route.

The project had to be reconstructed and rebuilt ahead-of-time with IL2CPP.

### Compatibility fixes

Major categories of fixes included:

- Legacy Unity 4 component shortcuts
- Boo/UnityScript decompiler references
- Duplicate assembly attributes
- Removed WebPlayer and mesh APIs
- C# 9 struct initialization limits
- PC resolution selection on a phone display
- PC render-texture presentation
- Dummy exported shaders
- Empty exported ScriptableObjects
- UIScene lifecycle adoption
- Framework signing
- Hidden keyboard/gamepad input
- Fullscreen camera and background fitting

### Debugging method

The port was not fixed by guessing one change at a time. Each round used evidence to identify the failing layer:

- Full GitHub Actions job logs for compile and packaging failures
- Native launch logs for crashes before managed code
- Boot logs for initialization exceptions
- Renderer scans for overlays, backgrounds, and offscreen staging
- Dialog definition counts for the dialog stall
- Printed shader source for the darkness/garble problem
- Asset YAML inspection for empty ScriptableObjects
- Phone screenshots for brightness, zoom, stretch, and fullscreen fit

Several attractive theories were explicitly ruled out by logs, including gamma/color space, texture caps, mipmaps, material color, dialog lookup IDs, embedded JSON recovery, and serializable attributes.

### Rendering solution

The original PC presentation chain rendered the game into a texture and displayed that texture through a quad. On iPhone, that chain produced a black design area.

The final port:

- Renders the main camera directly to the screen
- Disables the presentation camera/quad path
- Removes named tint/flash overlays that cover the design
- Replaces dummy tk2d/font shaders in place
- Expands the camera to the phone aspect ratio
- Renders the 1200×900 design at 80% of screen height
- Uniformly cover-scales true backgrounds
- Leaves HUD bars and panels unscaled
- Hides offscreen staged objects until they enter the design area

This avoids cropping gameplay, distorting characters, stretching the HUD, or using blurred side bars.

### Dialog data recovery

AssetRipper reconstructed the project structure but exported dialog ScriptableObjects without their custom fields. The exported assets contained only a script reference and name.

Recovery required generating typetrees from the original Managed DLLs, parsing the original serialized files, resolving cross-file object references, converting the recovered data to Unity YAML, and injecting it into the empty assets.

Final recovery totals:

- 4,481 of 4,589 MonoBehaviours decoded in the successful typetree pass
- 334 dialog assets recovered
- 1,423 dialog steps recovered
- Intro dialog recovered with 33 steps
- 45 Query dialog scenes remained empty

### Input

The PC game expects mouse-style interaction. On iPhone, Unity touch-as-mouse provides the tap path.

Hidden keyboard and gamepad polling was neutralized so only touch input can press anything:

- `Input.GetKey*` → `false`
- `Input.GetButton*` → `false`
- `Input.GetAxis*` → `0`
- `Input.anyKey*` → `false`

Touch-as-mouse remains enabled.

### Signing and launch

The IPA is unsigned for sideloading, but its frameworks still need consistent ad-hoc signatures for the test environment. The workflow signs frameworks and dylibs explicitly from the inside out, then signs the app and verifies `UnityFramework`.

The workflow also adds UIScene lifecycle support because the Unity version used for the rebuild predates the newer iOS SDK launch requirement.

### Privacy and distribution boundaries

The reconstructed project and IPA contain full game data, so they belong in private storage only.

This README intentionally excludes:

- Game files
- Reconstructed project files
- IPA files
- Extracted assets
- Private storage identifiers or links
- Credentials and secret values
- Device logs containing private paths or account details

Secret names may appear in the sanitized workflow as placeholders. Their values are never included.

---

## License and Sharing Note

This README is a technical write-up of a personal iOS porting project.

It does not include:

- The HuniePop game
- Game assets or extracted game data
- A reconstructed Unity project
- An IPA or other playable build
- Private download links or storage identifiers
- Credentials, tokens, passwords, or secret values

HuniePop and its artwork, characters, names, and other game content belong to their respective rights holders.

Anyone attempting a similar rebuild should use their own legally obtained game files, keep game-data-bearing outputs private, and store credentials only in repository secrets.
