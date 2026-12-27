# Unity Game → iOS Porting Guide

> Single-file edition: the full guide, templates, and checklists are all in this one README, so it can be uploaded to GitHub from a phone in one file.

How to take an old PC Unity game you own and rebuild it as a native iOS app
using only GitHub Actions (no Mac, no PC required) — the route proven on a
Unity 4-era dating-sim/puzzle game in December 2026.

> **Public-safe:** This guide contains no game files, no assets, no ROMs,
> no credentials, and no private links. You must supply your own legally
> obtained copy of any game. Keep your reconstructed project and built IPA
> private — they contain the full game data.

## The route in one picture

```
Your PC game files (private storage)
        │
        ▼
AssetRipper reconstructs a Unity project
        │
        ▼
Fix decompiled scripts for modern Unity (2022.3 LTS)
        │
        ▼
Unity builds IL2CPP Xcode project (iOS, Metal)
        │
        ▼
Xcode builds unsigned / ad-hoc-signed IPA
        │
        ▼
Sideload (e.g. LiveContainer) → test on device → read logs → iterate
```

## Why you can't just wrap the PC build

- iOS forbids JIT compilation, so the PC build's Mono runtime can't run.
- The fix is **IL2CPP**: Unity recompiles the game's C# to native ARM64.
- That means you need a *project*, not a cooked build — hence AssetRipper
  reconstruction from the cooked PC files.

## Docs

1. [01 — Reconstructing the project](#doc-01)
2. [02 — GitHub Actions + Unity setup](#doc-02)
3. [03 — Fixing decompiled scripts](#doc-03)
4. [04 — iOS launch crashes](#doc-04)
5. [05 — Black-screen debugging](#doc-05)
6. [06 — Dummy shaders & darkness](#doc-06)
7. [07 — Dialog/data stalls](#doc-07)
8. [08 — Touch-only input](#doc-08)
9. [09 — Logging that actually helps](#doc-09)
10. [10 — Version timeline (case study)](#doc-10)

Templates and checklists are included at the end of this file: [Templates](#templates) · [Checklists](#checklists) · [License / sharing note](#license-note)

## Golden rules

1. **Fix every unique error in the log**, not just the screenshot-visible one.
2. **Never guess binary/data values.** Capture real data or fail loud.
3. **Simulate transforms** against the real source before committing a build.
4. **First exception wins.** Later errors are usually knock-ons.
5. **A green build ≠ working game.** Only the device proves it.
6. **Keep game data private.** Public guide, private project/IPA.

---

<a id="doc-01"></a>

## 01 — Reconstructing the project

### Identify the engine first
Look inside the PC install:
- `*_Data/mainData`, `Managed/Assembly-CSharp.dll` → **Unity**
- UnityScript/Boo assemblies (`Assembly-UnityScript.dll`) → Unity 4 era
- `resources.assets`, `sharedassets*.assets` → cooked Unity data

Don't assume the engine from the genre. (Our case study was first guessed
to be Ren'Py; it was Unity 4.2-era.)

### AssetRipper export
- Download the macOS build (`.tar.xz` — extract with `tar`, not unzip;
  opening it as zip gives `BadZipFile`).
- AssetRipper 2.0's web API needs `application/x-www-form-urlencoded`
  fields (`Path`, `CreateSubfolder`). Sending multipart silently loads
  nothing and exports no `Assets` folder.
- Assert success in the workflow: log contains
  `Finished processing assets` **and** `exported/Assets` exists.
- Zip the reconstructed project and store it privately; later builds
  download it instead of re-ripping.

### What reconstruction loses
- **Shaders** become dummy placeholders (see doc 06) — the #1 visual trap.
- `[Serializable]` attributes on nested data classes may be dropped
  (see doc 07).
- Serialized IDs may collapse (e.g. every definition id = 0).
- Original project settings (color space, resolutions) may not survive.

---

<a id="doc-02"></a>

## 02 — GitHub Actions + Unity setup

### Runner
- A macOS runner with Xcode. Self-hosted (e.g. Bitrise) or GitHub-hosted
  `macos-*`. Self-hosted runners can stall queued — check runner status
  before assuming your workflow is broken.
- Committing a workflow file that triggers on push **auto-starts** the
  build. Don't also press "Run workflow" (duplicate builds).

### Install Unity headlessly
- Pin an exact version, e.g. **2022.3.62f2 LTS + iOS Build Support**.
- Install exactly once. `yes | unity install | tee` under `pipefail`
  breaks on SIGPIPE and can trigger a bogus second install
  ("Editor already installed", exit 6).
- The iOS module lives **beside** Unity.app, not inside it:
  `/Applications/Unity/Hub/Editor/<version>/PlaybackEngines/iOSSupport`

### Licensing
- Manual `.alf` activation of Personal licenses is no longer supported.
- Use a free Unity ID; store email + password as **GitHub repo secrets**
  (e.g. `UNITY_USERNAME`, `UNITY_PASSWORD`). Username = account **email**,
  not display name. Never paste passwords in chat/issues/commits.

### Storage
- GitHub artifact storage fills up fast with ~225 MB IPAs. Upload outputs
  and logs to private cloud storage instead; keep artifacts off.
- IPA-only uploads when game data is unchanged save space/time.

### Build settings that matter
- Scripting backend **IL2CPP**, architecture ARM64, graphics API **Metal**.
- Managed stripping **disabled** while debugging (stripping can remove
  reflection-used code).
- Deployment target must satisfy the runner's Xcode (Xcode 27 rejects
  iOS 13.0; use 15.0+). Set it in PlayerSettings, the `.pbxproj`, and the
  `xcodebuild` override so all three agree.
- Color space: set it in `ProjectSettings.asset` (`m_ActiveColorSpace`)
  **before** Unity opens the project. Setting it in the same batchmode
  session as BuildPlayer may never take effect. (Check first — the
  project may already be Gamma; forcing it can be a no-op.)

---

<a id="doc-03"></a>

## 03 — Fixing decompiled scripts (Unity 4 → 2022.3)

Expect hundreds of errors at first, in waves: firstpass (post-effects)
compiles before main game code, so main-code errors only appear after
firstpass passes. Count **unique** errors; fix all of them per round.

### Proven transforms
| Old (Unity 4) | Fix |
|---|---|
| `using Boo...;` / `using UnityScript...;` | delete; map qualified legacy types |
| `Properties/AssemblyInfo.cs` duplicate `AssemblyVersion` | delete file + `.meta` |
| `.camera` shortcut | `.GetComponent<Camera>()` |
| bare inherited `camera.` | `GetComponent<Camera>()` — scope-aware! |
| `.renderer` / `base.collider` / `base.audio` / `base.rigidbody` | `GetComponent<...>()` |
| `camera.hdr` | `allowHDR` |
| `Camera.isOrthoGraphic` | `orthographic` |
| `RuntimePlatform.WindowsWebPlayer` | `WebGLPlayer` |
| `MeshCollider.smoothSphereCollisions` | remove statement |
| `AddComponent("X")` | `AddComponent<X>()` |
| `Graphics.DrawProceduralIndirect` | `DrawProceduralIndirectNow` |
| missing `RuntimeServices`/`Extensions` | small reflection stubs |

### Traps
- **Scope-aware renaming:** a file may declare its own `camera` variable
  in one method and use the inherited shortcut in another. Rename declared
  variables (any type, incl. `tk2dCamera`) inside their brace block only.
  A naive global replace rewrites declarations and creates syntax errors.
- **`hit.collider` is legitimate** (`RaycastHit.collider`). Only rewrite
  named Component/GameObject receivers; never global `.collider`.
- **Struct auto-properties** (decompiled tk2dUITouch): convert to fields,
  but struct field initializers are C# 10+ — Unity 2022.3 is C# 9.
  Use plain fields + `this = default;` first in each constructor.
- Audit proactively for other removed shortcuts (`.light`, `.animation`,
  `.guiText`, `Application.loadedLevel`, `Camera.mainCamera`, WWW,
  UnityEditor references, DllImport) across **all** scripts, and print
  remaining matches in the log.
- Print all CS errors + counts in the workflow log; fail loud.

---

<a id="doc-04"></a>

## 04 — iOS launch crashes (before any game code)

### Signing: sign inside-out
`CODE_SIGNING_ALLOWED=NO` leaves nested `UnityFramework.framework`
unsigned; the app dies instantly with empty Documents.
`codesign --deep` does **not** walk the iOS `Frameworks/` layout.
Sign every `Frameworks/*.framework` and `*.dylib` explicitly, then the
app, ad-hoc (`-s -`). Fail loud unless
`codesign -dv UnityFramework` shows `Signature=adhoc`.
An app-level verify passing proves nothing about the framework.

### UIScene lifecycle (iOS 27 SDK trap)
- Unity 2022.3.62f2 does not adopt the UIScene lifecycle (fixed upstream
  in 2022.3.72f1).
- Built with the iOS 27 SDK, UIKit asserts at launch
  (`__UIApplicationEvaluateRuntimeIssueForNoSceneLifecycleAdoption`,
  EXC_BREAKPOINT/SIGTRAP) inside `UIApplicationMain`, before the app
  delegate — logo-less instant crash, no managed log.
- Fix without upgrading Unity: add `UIApplicationSceneManifest` to
  Info.plist (single scene, `UIApplicationSupportsMultipleScenes=false`),
  a `UnitySceneDelegate` that attaches Unity's window to the
  `UIWindowScene` (with retries) and forwards lifecycle callbacks, and
  `application:configurationForConnectingSceneSession:options:` in the
  app controller.
- Validator trap: `strings ... | grep -m1` under `pipefail` dies with
  SIGPIPE and false-fails. Use plain `grep` (consumes all output).
  Same for `| head` without `|| true`.

### Prove the layer with native logs
Inject a constructor logger into both `MainApp/main.mm` and
`Classes/main.mm` writing to Documents: paths, framework existence,
`dlopen` handle/error, checkpoints (`runUIApplicationMain`,
`didFinishLaunching`, scene connect), signal handler incl. **SIGTRAP**
with backtrace, stdout/stderr redirect. Which checkpoint is last names
the dying layer exactly.

---

<a id="doc-05"></a>

## 05 — Black-screen debugging (game runs, nothing shows)

Work the layers in order; each log checkpoint rules layers out:

1. **Init abort:** first exception in boot log. Example: duplicate
   dictionary key in a data-table constructor aborted `GameManager.Init`,
   leaving thousands of knock-on NREs. Fix: statement-form
   `dict.Add(k, v);` → `dict[k] = v;` (idempotent) in data classes.
   Guard each subsystem `Init()` individually so one failure can't abort
   the rest.
2. **PC resolution filter:** game built its resolution list from
   `Screen.resolutions`, deleted every non-4:3 entry, then indexed
   `list[Count-1]` = `list[-1]` on iPhone. Fix: synthetic design
   resolution list (e.g. 1200×900), comment out PC `Screen.SetResolution`
   calls, use screen aspect for the render camera.
3. **Render chain:** main camera → render texture → layer quad → render
   camera is fragile. Bypass it: main camera renders **direct to screen**
   (`targetTexture = null`), render camera + quad off, disable any
   `tk2dCamera` that overrides per-frame, far plane generous (camera at
   z=-1000 with far=1000 clips exactly at z=0), full-screen rect.
   A colored clear color (e.g. dark purple) splits "camera clear works"
   from "sprites missing" in one screenshot.
4. **Stuck overlay:** a design-sized fade/tint overlay stuck opaque covers
   exactly the design area while art shows at the sides. Scan renderers
   periodically; disable named `*Overlay*/*Tint*/*Flash*` renderers above
   a size threshold — but **never** `*Background*` (killing legit
   backgrounds leaves a grey void), and mind thresholds: a 1200×687 tint
   slipped under a ≥700 height rule and dimmed everything.
5. **Pillarbox:** set camera aspect to the design ratio (4:3), centered
   rect, black bars. Full-screen aspect shows beyond-design fragments at
   the edges. Maintain rect/aspect in a periodic enforcer; watch touch
   alignment under the pillarbox next.

---

<a id="doc-06"></a>

## 06 — Dummy shaders: darkness + garbled sprites

**The single most misleading trap.** AssetRipper exports shaders as
dummies (`//DummyShaderTextExporter`): an **opaque Lambert surface
shader** that ignores vertex color and texture alpha, lit only by
ambient light (~0.2).

Symptoms, both from that one shader:
- **Uniform darkness** — white UI text renders grey (Lambert × ambient).
- **Garbled/fragmented sprites** — opaque atlas quads show neighbouring
  atlas fragments where alpha should cut them out.

Dead ends that waste builds (all proven no-ops in the case study):
- Forcing Gamma color space when the project is already Gamma.
- Raising texture `maxTextureSize`/disabling mipmaps when already fine.
- Whitening material `_Color` — tk2d materials have no `_Color` property.
- Runtime shader swap via `Shader.Find` — an unreferenced shader in
  `Assets/` is stripped from the build; `Shader.Find` returns null.
  (Put backup shaders in `Assets/Resources/` if you need Find.)

**Fix:** replace every dummy shader **in place** (same name/GUID, so all
materials pick it up) with a real unlit shader:
`tex2D(_MainTex, uv) * vertexColor`, alpha blending
(`Blend SrcAlpha OneMinusSrcAlpha`), `ZWrite Off`, `Cull Off`.
Dummy depth-mask shaders become `ColorMask 0` + `ZWrite On`.
Print every dummy found in the build log; fail loud if zero replaced.
Exclude Depth shaders from any generic runtime swap, or masking breaks.

---

<a id="doc-07"></a>

## 07 — Dialog / data stalls (no crash, nothing happens)

Silent stalls usually mean deserialized data is empty, not code crashing:

- **Collapsed IDs:** every dialog definition deserialized with `id=0`
  (names intact). Dictionary `Add` then throws duplicate-key (doc 05),
  or lookups silently return the wrong/null definition.
- **Missing `[Serializable]`:** nested step/line/branch classes lost the
  attribute in decompile, so Unity deserializes definitions with empty
  step lists. `PlayDialogScene` with `steps.Count == 0` silently does
  nothing — HUD and character present, no dialog, no exception.
- Fixes: audit data classes and add `[System.Serializable]` where
  missing; make lookups fall back instead of returning null; log
  `id=`, `name=`, `steps=` per definition so one log read proves it.
- Distinguish hidden window vs alpha-0 vs input-not-landing by logging
  dialog renderer enabled/active/bounds/vertex-alpha and every tap.

---

<a id="doc-08"></a>

## 08 — Touch-only input (remove hidden controls)

PC games poll keyboard/gamepad everywhere. On iPhone only touch should
press anything — hidden input sources cause phantom presses and
collisions with custom controls.

- Rewrite across all scripts (balanced scanner, not regex-only):
  `Input.GetKey/GetKeyDown/GetKeyUp/GetButton*` → `false`,
  `GetAxis/GetAxisRaw` → `0f`, `anyKey/anyKeyDown` → `false`.
- Print a full audit + kill count in the build log.
- **Keep touch-as-mouse**: Unity maps touches to mouse position/buttons,
  which is how taps reach a PC game's UI. Removing that breaks everything.
- Log taps (mouse/touch/screen coords) while debugging input alignment,
  especially under a pillarboxed camera rect.

---

<a id="doc-09"></a>

## 09 — Logging that actually helps

You can't attach a debugger to a sideloaded IPA easily. Ship evidence:

- **Boot log** (Documents): earliest stages
  (SubsystemRegistration → AfterAssembliesLoaded → BeforeSplashScreen →
  BeforeSceneLoad), exceptions **deduped** (first per type+message+stack
  top — otherwise 400 KB of repeats), color space, camera state.
- **Native log**: constructor checkpoints, dlopen result, scene/window
  attach (doc 04).
- **Crash log**: signal handler incl. SIGTRAP + backtrace, uncaught
  exceptions, stdout/stderr redirect.
- **State dumps on a timer**: largest renderers (name/bounds/shader/
  texture/color), dialog state, material swaps — each kill/swap logged
  with the object's name so the culprit is named, not guessed.
- **Screenshot to Documents** a few seconds in (relative filename —
  doubling `persistentDataPath` silently fails to store).
- **Print suspect source in the build log** (camera manager, dialog
  manager, shader text, sample `.meta` files) when you can't read the
  project locally. That print is what proved the dummy-shader cause.
- Workflow hygiene: validate YAML, `bash -n` every run block, compile
  embedded Python, AST-scan for undefined names, audit env vars reaching
  Python/C# (unexported shell vars → `KeyError`), and execute transforms
  against real/synthetic source before committing. Two case-study builds
  died on exactly these (`_pathlib` NameError, unexported `PROJECT`).

---

<a id="doc-10"></a>

## 10 — Case study timeline (34 builds, Dec 2026)

A Unity 4-era PC game → iOS, GitHub-Actions-only, phone-tested.

| Builds | Layer | Proven cause → fix |
|---|---|---|
| v1–v3 | Reconstruction | tar.xz opened as zip; AssetRipper API needs form-urlencoded → project exported |
| v4–v6 | Unity install/license | pipefail SIGPIPE double-install; iOS module beside Unity.app; secrets-based license |
| v7–v14 | Compile waves | Boo namespaces, AssemblyInfo, `.camera`/`.renderer` shortcuts, scope-aware renames, struct rules → clean compile |
| v15 | Xcode | deployment target 13.0 rejected → 15.0 everywhere |
| v16–v18 | Signing | nested UnityFramework unsigned; `--deep` doesn't walk Frameworks → inside-out ad-hoc signing |
| v19–v21 | Launch | iOS 27 SDK + no UIScene lifecycle → SIGTRAP in UIApplicationMain → scene manifest + delegate |
| v22 | Init | duplicate dictionary key aborted GameManager.Init → indexer assignment |
| v23–v24 | Camera | PC 4:3 resolution filter emptied list on iPhone → synthetic 1200×900 |
| v25 | Render chain | RT-quad chain black → direct-to-screen main camera |
| v26–v27 | Overlay/pillarbox | stuck tint overlay; backgrounds wrongly killed → named-only kills, 4:3 pillarbox |
| v28–v30 | Darkness dead ends | Gamma/atlas/material-color all no-ops; runtime shader stripped |
| v31–v32 | **Dummy shaders** | opaque Lambert dummy = darkness + garble → replace in place, unlit alpha-blend |
| v33–v34 | Dialog stall | all definition ids = 0; missing `[Serializable]` suspect; touch-only input audit |

Result at v32: full-brightness title and clean gameplay sprites on device.
Dialog progression was the remaining layer at v34.

**Lesson:** most rounds were lost to guessing at a layer the logs hadn't
proven yet. The rounds that worked printed the suspect source/state into
the log first, then fixed exactly what it showed.

---

<a id="templates"></a>

## Templates

Copy these into your own private build repo and fill in the TODOs. They contain placeholders only — no game files and no secret values.

### Workflow skeleton (`workflow-skeleton.yml`)

```yaml
# Sanitized skeleton — fill in your own private storage/secrets.
# No game files, IDs, or credentials belong in a public copy of this file.
name: Unity iOS Port
on:
  push:
    paths: [".github/workflows/*.yml"]
  workflow_dispatch:

env:
  UNITY_VERSION: 2022.3.62f2
  PROJECT_ZIP_NAME: Reconstructed_Project.zip  # your private upload

jobs:
  build:
    runs-on: macos-15  # or your self-hosted macOS runner label
    steps:
      - name: Marker and disk check
        run: df -h && xcodebuild -version

      - name: Download reconstructed project (private storage)
        env:
          # GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET / GOOGLE_REFRESH_TOKEN
          # as repo secrets, or your own private download step.
          STORAGE_SECRET: ${{ secrets.STORAGE_SECRET }}
        run: |
          echo "TODO: download $PROJECT_ZIP_NAME privately and unzip"
          test -d project/Assets

      - name: Install Unity editor and iOS module headlessly
        run: |
          echo "TODO: install $UNITY_VERSION + iOS module exactly once"
          test -d "/Applications/Unity/Hub/Editor/$UNITY_VERSION/PlaybackEngines/iOSSupport"

      - name: Activate Unity license
        env:
          UNITY_USERNAME: ${{ secrets.UNITY_USERNAME }}
          UNITY_PASSWORD: ${{ secrets.UNITY_PASSWORD }}
        run: echo "TODO: headless activation with secrets"

      - name: Compile fixes for decompiled scripts
        run: |
          # Apply docs/03 transforms; print all CS errors + counts; fail loud.
          echo "TODO"

      - name: Build iOS Xcode project with Unity
        run: |
          # IL2CPP, ARM64, Metal, stripping disabled while debugging.
          # Replace dummy shaders in place first (docs/06).
          echo "TODO"

      - name: Build IPA with Xcode
        run: |
          # Deployment target 15.0+; UIScene manifest (docs/04);
          # sign Frameworks/*.framework + *.dylib, then app, ad-hoc.
          echo "TODO"

      - name: Upload IPA and logs to private storage
        run: echo "TODO: private upload only — IPA contains full game data"
```

### Unlit vertex-color shader (`UnlitVertexColor.shader`)

```hlsl
// Replacement body for dummy tk2d-style shaders (docs/06).
// Keep the original Shader "name" line when replacing in place so
// existing materials pick it up by GUID/name.
Shader "Custom/UnlitVertexColor"
{
    Properties { _MainTex ("Base (RGB) Trans (A)", 2D) = "white" {} }
    SubShader
    {
        Tags { "Queue"="Transparent" "IgnoreProjector"="True" "RenderType"="Transparent" }
        Cull Off
        Lighting Off
        ZWrite Off
        Blend SrcAlpha OneMinusSrcAlpha
        Pass
        {
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #include "UnityCG.cginc"
            struct appdata { float4 vertex : POSITION; float2 uv : TEXCOORD0; fixed4 color : COLOR; };
            struct v2f { float4 pos : SV_POSITION; float2 uv : TEXCOORD0; fixed4 color : COLOR; };
            sampler2D _MainTex;
            v2f vert (appdata v) {
                v2f o;
                o.pos = UnityObjectToClipPos(v.vertex);
                o.uv = v.uv;
                o.color = v.color;
                return o;
            }
            fixed4 frag (v2f i) : SV_Target {
                return tex2D(_MainTex, i.uv) * i.color;
            }
            ENDCG
        }
    }
}
```

---

<a id="checklists"></a>

## Checklists

### Pre-commit checklist (every build)

- [ ] YAML parses; step count as expected
- [ ] `bash -n` clean on every run block
- [ ] Embedded Python compiles; AST scan: zero undefined names
- [ ] Env audit: every var Python/C# reads is exported or step/global env
- [ ] Transforms executed against real (or faithful synthetic) source
- [ ] Replacement counts asserted fail-loud (zero matches = build fails)
- [ ] Version markers consistent (boot log string, build number, IPA name)
- [ ] Diff vs previous version is only the intended change
- [ ] No secrets, game files, or private IDs in the workflow
- [ ] Output/logs go to private storage; no artifacts if space is tight
- [ ] Remember: committing the workflow auto-starts the build — don't
      also press Run

### Device test checklist

- [ ] Delete the old guest/app container (stale unsigned containers lie)
- [ ] Fresh-import the new IPA; launch landscape if the game is landscape
- [ ] Wait ~10s past the Unity logo before judging
- [ ] Screenshot title + first gameplay screen
- [ ] Tap through: does touch land where it looks like it lands?
- [ ] If broken, send ALL Documents logs:
      native, boot, crash, stdout (+ screenshot file if present)
- [ ] Read the **first** exception / last checkpoint first
- [ ] Don't declare fixed on a green build — device proof only

---

<a id="license-note"></a>

## License / sharing note

This guide is original documentation of a porting process. It contains no
game assets, code from any game, or third-party proprietary material, and
may be shared publicly.

It does **not** grant rights to any game. Only port games you legally own,
keep reconstructed projects and built IPAs private, and do not distribute
them.
