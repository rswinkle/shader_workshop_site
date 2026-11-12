# Feature comparison: Shadertoy · FragCoord · Shader Workshop

Capability matrix for people choosing a shader playground or runtime. Ratings describe **support for that feature**, not overall product quality.

| | Meaning |
|--|--|
| 🟢 | **Yes** — solid, first-class support |
| 🟡 | **Partial** — present but limited, awkward, incomplete, or unreliable |
| 🔴 | **No** — not offered in a useful form |

**Columns:** [Shadertoy.com](https://www.shadertoy.com) · [FragCoord.xyz](https://fragcoord.xyz) · [Shader Workshop](https://shaderworkshop.com) (offline app; C/C++ source or any C ABI shared library; CPU software rendering via PortableGL)

Ratings prefer first-hand product knowledge and public docs (including [FragCoord’s changelog](https://fragcoord.xyz/changelog), current through **v1.4.9**, October 2026, and Shadertoy through November 2026). Audio rows that were previously **—** were confirmed with [FragCoord’s author](https://x.com/XorDev/status/2090940248968593753) (21 Aug 2026). Remaining catalog-item unknowns are listed at the bottom rather than guessed.

---

## Core rendering

| Feature | Shadertoy | FragCoord | Shader Workshop |
|---------|:---------:|:---------:|:---------------:|
| Image pass (`mainImage` / equivalent) | 🟢 | 🟢 | 🟢 |
| Multipass buffers (A–D style) | 🟢 | 🟢 | 🟢 |
| Float multipass storage (e.g. RGBA32F) | 🟢 | 🟢 | 🟢 |
| Independent per-pass resolution | 🟡 | 🟢 | 🟢 |
| Whole-buffer / full-frame control (CPU SIMD, custom frame loop) | 🔴 | 🔴 | 🟢 |
| Built-in pass recursion (N iterations per frame) | 🔴 | 🟢 | 🟢 |
| Multiple render targets (MRT) | 🔴 | 🟢 | 🔴 |
| GPU compute passes | 🔴 | 🟢 | 🔴 |
| Writable 1D / volume pass buffers | 🟡 | 🟢 | 🔴 |

**Notes**

- Shadertoy buffers are high-precision float; Image is 8-bit. Per-pass size is not free-form like dedicated tools (hence 🟡 on independent resolution).
- Shadertoy **VolumeA** (`mainVolume`, October 2026) is a writable volume pass: a `vec3` fragment coordinate in, fixed **128³** float voxels, and only the first channel stored. Sampling is trilinear, with mipmaps and the usual wrap modes ([iq’s example](https://www.shadertoy.com/view/fXKSW1), [feature notes](https://shadertoyunofficial.wordpress.com/2016/07/20/special-shadertoy-features/)). There is no writable 1D pass, so that row is 🟡. The separate **3D volume textures** row is the static catalog.
- FragCoord **32-bit float pass formats** are documented since 0.7.1 / 0.8 ([changelog](https://fragcoord.xyz/changelog)); HTML export and WebGPU honor float buffers and `u_main` feedback.
- Whole-buffer control is a **CPU-app** idea (`mainFrame` in Workshop). FragCoord’s **recursion** is separate and listed on its own row — not the same as a host-side frame pointer / SIMD loop. FragCoord **compute** (WebGPU; switch a pass between Fragment and Compute) is GPU compute, not `mainFrame`.
- FragCoord **MRT** (`fragColor1` / `fragData[i]`, sample via `u_passN_outL`) and **1D / cubemap / volume pass buffers** shipped in 1.3 *Output*. WebGPU **compute** has been on the free plan since 1.4.8, and 1D, cubemap, and 3D pass buffers since 1.4.9. The pass-settings Pro lock is disabled in the current editor, so MRT is usable on a free account as well. Pro on the pricing page is unlimited non-public shaders, unlimited articles, selling, monthly Marketplace credits, the REST API, and watermark-free embeds. WebGL HTML export still blocks non-2D buffers, MRT, compute, and native WGSL/Slang/HLSL. 1.4.1 added **WebGPU HTML** export for 2D single-render-target compute and native WGSL; MRT and non-2D buffers stay Embed-only.
- Workshop: `PASS_FMT_RGBA32F` / per-pass scale·absolute via `set_pass_config`; `mainFrame`; `pass_config.recursion` + `u_recursion` / `u_max_recursion`. No MRT, no GPU compute, no writable 1D/volume passes.

---

## Audio

| Feature | Shadertoy | FragCoord | Shader Workshop |
|---------|:---------:|:---------:|:---------------:|
| Procedural sound-out (`mainSound`) | 🟢 | 🔴 | 🟢 |
| Music / analysis textures as separate channel inputs (512×2 FFT + wave) | 🟢 | 🔴 | 🟢 |
| Always-on audio history (512×512 spectrogram) | 🔴 | 🟢 | 🟢 |
| Microphone input | 🟢 | 🟢 | 🟢 |
| Live post-mix / “what you hear” analysis | 🔴 | 🔴 | 🟢 |

**Notes**

- Shadertoy `mainSound` generates continuously as of November 2026 and can read the multipass buffers ([feature notes](https://shadertoyunofficial.wordpress.com/2016/07/20/special-shadertoy-features/), [example](https://www.shadertoy.com/view/scfcR4)). A heavy shader can underrun the audio buffer. Workshop streams on the CPU. FragCoord does not document Shadertoy-style `mainSound`.
- Shadertoy and Workshop bind classic **512×2** FFT+wave music/analysis textures as ordinary channels (multiple independent inputs). FragCoord does **not** — that row is 🔴. Music analysis on FragCoord is the next row: always-on `u_audio`, a **512×512** history (weighted FFT / waveform / raw FFT) as a **sampler2D on a single input** (mic, file, URL, or webcam). Confirmed with [Xor, 21 Aug 2026](https://x.com/XorDev/status/2090940248968593753); the independent-channel wording follows [the same thread](https://x.com/robertswinkler/status/2090947610966401523). Since 1.4.6 that history scrolls at 60 rows per second so the time axis matches at any frame rate, and wrap, filter, and mipmap flags in the uniform comment apply on WebGL2 and WebGPU.
- Workshop also has always-on `u_audio` from device **postmix** (what you hear). FragCoord `u_audio` is not post-mix of the full mix — hence 🔴 on that row (same confirmation).

---

## Video, camera & capture

| Feature | Shadertoy | FragCoord | Shader Workshop |
|---------|:---------:|:---------:|:---------------:|
| Webcam | 🟢 | 🟢 | 🟢 |
| Screen capture as input | 🔴 | 🟢 | 🟢 |
| Video file textures | 🟢 | 🟢 | 🟢 |
| Built-in freefly camera uniforms | 🔴 | 🟢 | 🟢 |

**Notes**

- FragCoord: live webcam **or** screen capture **or** a video file as a feed (redesigned `u_webcam` tuner: play/pause and seek for video sources). Workshop: separate `WEBCAM` and `SCREENCAP` channels. Linux `SCREENCAP` uses xdg-desktop-portal + PipeWire (GNOME/KDE Wayland and X11; compositor picker) and falls back to FFmpeg `x11grab` of the primary display if the portal is missing on X11. Windows: `gdigrab`. FPS / resolution prefs.
- Freefly: FragCoord `u_camera_pos` / `u_camera_dir` plus **gamepad** camera controls (1.3); Workshop adds `u_camera_view` and freefly prefs (keyboard + mouse).
- FragCoord video (and other media) is configured via the **sampler / input UI**: URL load plus a catalog of presets, with tabs filtered by sampler type (`sampler2D` vs 3D, etc.).

---

## Inputs & media

| Feature | Shadertoy | FragCoord | Shader Workshop |
|---------|:---------:|:---------:|:---------------:|
| Keyboard | 🟢 | 🟢 | 🟢 |
| Mouse (position / click / drag style) | 🟢 | 🟢 | 🟢 |
| Cubemap textures (static assets) | 🟢 | 🟢 | 🟢 |
| Procedural cubemap pass (CubeA / `mainCubemap`) | 🟢 | 🟢 | 🟢 |
| 3D volume textures | 🟢 | 🟢 | 🟢 |
| sRGB texture sampling | 🔴 | 🔴 | 🟡 |
| Display color gamut (sRGB vs Display P3) | 🔴 | 🟢 | 🔴 |
| Custom local / URL media | 🟡 | 🟢 | 🟢 |
| Previous-canvas feedback without a free buffer (`u_main`) | 🟡 | 🟢 | 🟢 |

**Notes**

- Shadertoy keyboard is a **channel** texture. As of November 2026 it is 256×5: held, just-pressed, toggle, press time, and release time (`texelFetch` rows 0–4, [example](https://www.shadertoy.com/view/7cfcR4)). The added rows break older `texture()` lookups that assumed the previous height. FragCoord and Workshop expose keyboard without using a channel slot (Workshop: always-on array).
- Shadertoy previous-frame feedback is usually **buffer self-bind** (🟡 vs dedicated previous-main). FragCoord/Workshop: `u_main` (Workshop also under recursion). FragCoord 1.3.1 fixed ping-pong / `u_main` export and thumbnail capture.
- FragCoord media: **URL grab** (similar idea to Workshop custom loads) **and** a built-in catalog in the sampler configuration panel (1.3: hide tiles, favorites, Poly Haven and procedural textures). Equirectangular cubemaps upload on WebGPU. CubeA-style **cubemap pass buffers** are first-class on FragCoord (1.3) and included on the free plan since 1.4.9.
- Workshop Cube A is a hidden pass (`mainCubemap`, no `rayOri`, no tab): bind `CUBE_A` from Misc. RGBA8; face size is a Behavior preference (128 / 256 / 512 / 1024, default 256). Static cubemap assets remain on the Cubemaps tab. A static cubemap can also be built from one equirectangular image (file or URL).
- **sRGB texture sampling** decodes U8 RGB to linear at sample time. Shadertoy and FragCoord return the stored bytes as 0–1. Workshop’s channel checkbox does the decode for static 2D textures and static cubemaps (off by default; same inputs as mipmaps). Buffers, video, webcam, screen capture, volumes, and Cube A stay linear. The window is still RGBA8 with no output encode.
- **Display color gamut** is separate from that. FragCoord `u_color_gamut` picks the output gamut (0 = sRGB, 1 = display-p3) under Settings → Viewport. Shadertoy’s canvas is sRGB and has no Display P3 switch. Workshop has no display-gamut control.

---

## Playback, export & authoring

| Feature | Shadertoy | FragCoord | Shader Workshop |
|---------|:---------:|:---------:|:---------------:|
| Pause / time scrub / FPS control | 🟡 | 🟢 | 🟢 |
| Global canvas resolution control | 🟡 | 🟢 | 🟢 |
| Screenshots | 🟢 | 🟢 | 🟢 |
| Live video record | 🟡 | 🟢 | 🟢 |
| Offline video export | 🔴 | 🔴 | 🟢 |
| Audio-only export | 🔴 | 🔴 | 🟢 |
| Custom parameters UI | 🟡 | 🟢 | 🟢 |
| In-browser GLSL (or multi-lang) editor | 🟢 | 🟢 | 🔴 |
| C/C++ source, or any C ABI shared library | 🔴 | 🔴 | 🟢 |
| In-editor AI assistant | 🔴 | 🟢 | 🔴 |
| Offline native app / local binaries | 🔴 | 🔴 | 🟢 |
| CPU software path (no GPU required to run) | 🔴 | 🔴 | 🟢 |
| Live CPU thread count and OpenMP schedule | 🔴 | 🔴 | 🟢 |

**Notes**

- Shadertoy time/resolution controls and export are more limited than dedicated tools.
- FragCoord: strong time/resolution control (1.3.2: click timeline to play/pause, drag to seek; the viewport resolution button cycles 2×, 1×, ½×, ¼×, and video export keeps resolution, aspect, frame rate, bitrate, and duration). Compile leaves pass buffers and `u_frame` alone; Restart clears time, frame, and ping-pong history (1.4.4). Export targets include WebGL HTML, WebGPU HTML, Shadertoy, HLSL, Metal, WGSL, SKSL, Slang, and Golf. Capture and Display are inspector panels (1.4); width, height, and Square left the Display panel in 1.4.9. Live video record includes audio, loop settings, live WebM capture, a code overlay option, and 1.4.1 compute-pass PNG/WebP/WebM/MP4 via the live WebGPU viewport. No standalone audio-only file export ([Xor, 21 Aug 2026](https://x.com/XorDev/status/2090940248968593753)). PWA install exists; still not a native offline binary.
- **Offline video export** is the film-button bake. It writes a time range at a constant FPS, ignoring vsync and the shader FPS cap, so a slow shader still hits that rate and a fast shader finishes faster than real time. Encoding quality is separate from the live recorder. Mouse, keyboard, and freefly stay frozen for the bake. Shadertoy and FragCoord record what is playing live.
- FragCoord **AI assistant** (1.4, off unless you enable it): chat, compile-error fixes, explain selection, generate-from-prompt, optional inline completions. Hosted use includes a small free pool, then Pro credits. Bring-your-own-key accepts Anthropic, OpenRouter, and other OpenAI-compatible endpoints, with an optional model id (1.4.4). Apply/generate support GLSL and native WGSL, including multi-pass projects with MRT, compute, and pass settings (1.4.9); other languages stay explain-only. Shadertoy and Workshop have no in-app assistant.
- Workshop compiles C and C++ when you save the source. A shared library you built yourself, in Zig, Rust, Odin, Go, Nelua, Intel assembly (gcc or fasm), or any other C ABI language, is not compiled by the app. Saving a new `.so` or `.dll` hot-reloads it. FragCoord’s GLSL, WGSL, Slang, and HLSL support is the in-browser editor row, not a C ABI. `do_user_gui` is the custom parameters UI. MP4 (with audio) and audio-only export.
- Workshop’s Performance controls set the shader thread count and the OpenMP schedule (static, guided, or dynamic) while the shader is running. Shadertoy and FragCoord schedule work on the GPU.

---

## Analysis, community & niche

| Feature | Shadertoy | FragCoord | Shader Workshop |
|---------|:---------:|:---------:|:---------------:|
| Expression inspect / intermediate visualization | 🔴 | 🟢 | 🔴 |
| NaN / Inf / OOR pixel flags | 🔴 | 🟢 | 🔴 |
| Instruction / cost heatmap | 🔴 | 🟢 | 🔴 |
| Frame-time history graph | 🔴 | 🟢 | 🟢 |
| Social explore / likes / publish | 🟢 | 🟢 | 🔴 |
| SoundCloud integration | 🔴 | 🟢 | 🔴 |
| VR pass (`mainVR`) | 🟢 | 🔴 | 🔴 |
| Shared “Common” / snippet library | 🟢 | 🟢 | 🟢 |
| MIP-mapped sampling modes | 🟢 | 🟢 | 🟡 |

**Notes**

- FragCoord’s inspector suite (Tuner, Inspect, Errors, Frames / Speed tab, Heatmap) is a core product differentiator ([Xor’s overview](https://mini.gmshaders.com/p/fragcoord)). Later changelog items: rebuilt Inspect, Speed tab with per-pass GPU time, heatmap memory estimates, HDR / `u_color_gamut`. **1.4 Inspect Graph** overlays up to four 1D curves (or a 2D heatmap) of GLSL expressions — helpers, textures, channel toggles, lockable/log axes, cursor readouts. 1.4.8–1.4.9 add public Performance by hardware (low / mid / high GPU tiers) and Fast / Moderate / Heavy Explore tags from a saved Speed benchmark. The owner also sees compile errors, lost GPU contexts, and out-of-memory faults grouped by GPU tier.
- Workshop **Speed** tab is a first-class frame-time graph (shader-work ms, hover samples, click-to-pause, 64/128/256 window, FPS-budget line). Debug tooling is otherwise normal C tooling, not expression recompile. NaN overlay and tile heatmap are still open.
- **SoundCloud on Shadertoy:** integration has been **broken for years** after SoundCloud API changes (community reports and related tools cite the same breakage). Rated 🔴 as not useful in practice, even if UI remnants remain. FragCoord added working SoundCloud-driven audio-reactive shaders in 0.9.1 (proxy + redesigned audio picker). 1.4.9 restored playback after SoundCloud dropped progressive MP3 for AAC HLS. Workshop never offered it.
- Workshop “Common” is headers / `#include` rather than a web Common tab — same job, different (and for this product, more natural) model. FragCoord’s Common tab plus a community snippet library (save / share / autocomplete); 1.4 snippet pages add usage stats, a preview, and Insert into editor.
- MIP modes: Shadertoy and FragCoord both support MIP/filter configuration for samplers (FragCoord also mips float buffers). Workshop builds a real mip chain for **static 2D textures and cubemaps** (channel checkbox / `texture_settings.mipmap`; `texture2DLod` / `texture2DGrad` when automatic derivatives are unavailable). Ignored for volumes, video, audio, buffers, webcam, screen capture, and Cube A — hence 🟡, not 🟢.

---

## How to read this

| Product | Best thought of as… |
|---------|---------------------|
| **Shadertoy** | Reference **community GLSL** multipass site (buffers, CubeA, VolumeA, realtime `mainSound`, social); some integrations (e.g. SoundCloud) are effectively dead. |
| **FragCoord** | Browser **analysis / authoring IDE** (inspect + expression graph, heatmap, tuner, recursion, camera, full media catalog + URLs, `u_audio`, MRT / compute / non-2D buffers, AI assistant, articles, export). Compute and non-2D pass buffers are on the free plan (1.4.8–1.4.9). |
| **Shader Workshop** | **Offline runtime**: C/C++ source or any C ABI shared library; multipass/float/res, media (video, volumes, mic, webcam, screen), Cube A, freefly, recursion, `u_main` / `u_audio`, mipmapped and optional sRGB static textures, live CPU threads, Speed-tab frame graph, export — **no GPU required**. |

### Still unscored (avoid guessing)

- Exact parity of every asset catalog item across products

Ratings reflect product capability as understood **November 2026** (Shader Workshop sRGB sampling, C ABI shared libraries, live OpenMP schedule; FragCoord through [changelog](https://fragcoord.xyz/changelog) **1.4.9**, with audio-row confirmations from [Xor](https://x.com/XorDev/status/2090940248968593753); Shadertoy realtime `mainSound`, VolumeA, and keyboard timers). Products change; corrections welcome via the [issue tracker](https://github.com/rswinkle/shader_workshop_tracker).
