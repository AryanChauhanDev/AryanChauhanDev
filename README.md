<div align="center">

<img src="assets/banner.png" alt="Aryan Chauhan — MCA Cloud and DevOps, Game AI and Systems Builder" width="100%" />

<img src="assets/aryan-anime-profile.png" alt="Aryan Chauhan anime profile artwork" width="220" />

# Aryan Chauhan

### MCA (Cloud & DevOps) · Chandigarh University

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=800&color=58A6FF&center=true&vCenter=true&width=760&lines=MCA+Cloud+%26+DevOps+%40+Chandigarh+University;Game+%2B+AI+%2B+Systems+Builder;Building+DEADLY+ROADS%2C+Orbit+AI+%26+CU+Student+Portal;Ship+it.+Test+it.+Document+it." alt="Typing animation: MCA Cloud and DevOps, Game AI and Systems Builder" />

<p>
<a href="https://github.com/AryanChauhanDev?tab=followers"><img src="https://img.shields.io/github/followers/AryanChauhanDev?label=Followers&style=for-the-badge&color=blue" alt="GitHub followers" /></a>
<img src="https://komarev.com/ghpvc/?username=AryanChauhanDev&style=for-the-badge&color=blue" alt="Profile views" />
<a href="https://aryanchauhandev.github.io/deadly-roads-simulator/"><img src="https://img.shields.io/badge/Play-DEADLY%20ROADS-red?style=for-the-badge" alt="Play DEADLY ROADS" /></a>
</p>

I build ambitious software end to end — a browser-based Himalayan truck and bus simulator, a fully automatic macOS optimizer, and a native Android student portal — with honest testing, documentation, and shipped releases at every step.

</div>

---

## Featured projects

### [DEADLY ROADS: World Truck & Bus Simulator](https://github.com/AryanChauhanDev/deadly-roads-simulator) · [Play live](https://aryanchauhandev.github.io/deadly-roads-simulator/) · [Latest release](https://github.com/AryanChauhanDev/deadly-roads-simulator/releases)

<img src="https://raw.githubusercontent.com/AryanChauhanDev/deadly-roads-simulator/muse/graphics-ui-overhaul/docs/graphics-overhaul/screenshots/v0912-sach-avalanche-surge-1280.png" alt="DEADLY ROADS v0.9.12 Sach Pass Snow Avalanche Surge — rolling snow cloud plunging off the cliff edge, active crimson disaster alert, contextual Rescue button" width="100%" />

A Himalayan & extreme world off-road truck and bus simulator that runs entirely in the browser. Built with Babylon.js, Havok WebAssembly physics, React, TypeScript, and VitePWA.

- **S++ procedural audio for all 152 vehicles (`v0.9.23`)** — phase-locked combustion PCM buffers (I3/I4/I6/V8/V12 & vintage 1/2-cyl thumper tractors), true **EV city buses** (inverter PWM whine + AVAS + regen), spool-lagged turbo & flutter/BOV, Jake brake, auxiliaries (reefer/mixer/hydraulics), tuned multi-tube air horns, starter crank, pneumatic doors/shift hiss, cab insulation, and stereo tunnel/canyon convolution reverb (`43/43` suites, `1,350/1,350` passing tests).

- **AAA cockpits for all 150 vehicles (`v0.9.22`)** — dedicated **ETS2/SnowRunner truck** (unobstructed 6-dial + OLED nav console), **Bus Simulator 21 coach** (65–72% clear panoramic road view + transit terminal), and **Farming Simulator 25 tractor** (narrow RPM pod, 3-spoke wheel + spinner knob, joystick/field monitor, painted hood & vertical exhaust stack) verified live (`0 console errors`, `42–48 pres · 25–27 ren`).

- **150 GLB rig audit, hitch clearance & grounded spawn (`v0.9.20`–`v0.9.21`)** — removed protruding donor suspension blocks & world-AABB wheel rescaling across all 150 GLB trucks/buses/tractors; scaled tractor interiors and cleared rear overhangs on all 50 tractor hitches; paused physics during async launches + preloaded chunks on Winch/Tow; clean front co-driver Bus `Passenger` view (**`60 pres · 30 ren · WebGL2`**, **`0 console errors`** live).

- **4× Cab FPS, zero shader errors & trailers on all tractors (`v0.9.18`–`v0.9.19`)** — enforced mirror refresh cadence & reused `Color3` objects (live `Desert Canyon` `Cab` **`12 → 44–51 pres`**, `Chase` **`54–60 pres`**); kept terrain samplers `<= 14` (eliminating WebGL2 `MAX_TEXTURE_IMAGE_UNITS(16)` errors & beige void); cleaned GLB cab floating handles/mirrors; clamped vertical tyre curtains; grounded Garage vehicle swaps; deduplicated Co-Driver alerts; and hitched loaded rear cargo trailers to all 50 catalog tractors and all AI tractors.

- **Rebase map stability & environment grounding (`v0.9.17`)** — fixed Babylon 9 frozen-node `computeWorldMatrix` short-circuit causing terrain/road chunks to vanish after 500 m floating-origin rebases; smoothed cliff/switchback/bisector terrain continuity across all 12 levels; lifted `garuda-k650` cargo bed clear of rear dual tyres; replaced cube chicane boulders with fractured rocks and grounded roadside signs, bollards, walls, and tea stalls.

- **Grounded rockfalls, camera overhaul & loaded tractor trailers (`v0.9.16`)** — radius-scaled fractured boulder cleavage with zero floating rocks on flat/no-wall terrain and no settle teleports; cleaned bus/truck/GLB-tractor cab & passenger aisle views with full tractor+trailer `Chase`/`Orbit`/Garage framing; and added textured rear cargo trailers (**timber logs**, **orchard sacks**, heaped **quarry gravel**) with spinning wheels.

- **Realistic mountain disasters (`v0.9.15`)** — replaced floating balloon spheres & geometric dice with soft feathered radial-alpha dust/snow billboard plumes (hidden until impact, low on deck) and jagged displaced matte rock boulders.

- **True Ackermann AI steering & visual bug fixes (`v0.9.14`)** — kinematic bicycle-model steering (`±30°` front wheels, real curved arcs for forward/oncoming/reverse traffic — zero sideways sliding), fixed X-ray tire tracks/dust (`renderingGroupId = 0`), slope-following water crossings (removed stretched cyan cliff ribbon), and matte grounded mudslide plumes.

- **AI grounding & real-life traffic passing (`v0.9.13`)** — eliminated flying wildlife/villagers and floating AI cars/trucks/buses via shared `MountainHeightField` grounding, 4-wheel roadbed contact sampling, GLB bounding refresh, slope-gradient caps, and real-life steering/heading-yaw passing (zero stopped crab-walking).

- **Cliff-fall rescue recovery & 3D mountain disasters (`v0.9.12`)** — Heavy Crane Rescue Recovery (`R` / `Rescue` / `Enter` winch / `2` tow / mobile `VEH → Rescue`) showing exact vertical drop depth, plus biome-matched **3D rockslides, avalanches, mudslides, and tremors** with physical boulder impulses, pulsing alerts, and `+180 CR` survivor bonus.

- **Driving-seat outward view & live mirrors (`v0.9.11`)** — ultra-clear `interiorGlassMat` swap inside cab views, slimmed A-pillars, rear-cab snorkel, amber front-corner guide poles, **fixed live wing mirrors** (`backFaceCulling = false`), **3D sunlit granite-and-glacier distant peaks**, natural `1.01 rad` cab FOV, pointer-drag head-look (`±106°`), and SnowRunner-style door-window cliff-lean.

- **Pro camera rig (`v0.9.10`, `C` or `1`–`6`)** — centered roof-clearing `Chase`, 6-dial `Cab` with ETS2 apex glance, mesh-clear `Hood` across all 152 vehicles, valley-side `Orbit Scout` (no auto-spin, terrain clamped), cliff-side `Wheel Crawl` fender cam, bus `Passenger` aisle view, plus pointer-drag free-look and scroll zoom.

- **12 hardened extreme maps & 50+ tactical set-pieces (`v0.9.9`)** — all 12 maps raised to **Difficulty 4–5 (9 Extreme)** with tighter `4.3–5.8 m` widths, deeper gorges (`210–510 m`), sharper switchbacks, and reference-game set-pieces: `black_ice_sheet` (*SnowRunner Imandra*), `boulder_chicane` (*BeamNG / Expeditions*), `cliff_washout_pinch` (*ETS2 Kirkenes / Yungas*), `corduroy_mud_trap` (*SnowRunner Taymyr*), and `ridge_gale_saddle`.
- **Live mud/ice/gust coupling, Quick-Winch & Skill Chain (`v0.9.9`)** — physical mud/rut/ice/washout/gale effects rewarding `4L` + `AWD` + `Diff-Lock` + `Retarder`, **SnowRunner-style Quick-Winch (`Shift+W`)** with 3D taut amber cable to inner-wall anchor bollards, **Live Off-Road Skill Chain & CR Banking** (`RAZOR EDGE`, `BOG CONQUEROR`, `CLEAN LINE`, `BLACK ICE SAVE`, `RETARDER DESCENT`, `NARROW PASS`), and turbo wastegate flutter / chassis clatter / winch chirp audio.
- **152 playable vehicles** — 2 original hero vehicles plus 150 distinct GLB fleet models (50 trucks, 50 buses, and 50 tractors), with a split-rail **Fleet Garage & 3D Showroom**, search, specifications, and drive-any support.
- **SnowRunner-inspired 6-dial cockpit & steering overhaul (`v0.9.8`)** — fixed steering column pitch with a sleek `0.40 m` matte-leather 4-spoke wheel (amber 12-o'clock band, brushed-aluminum spokes & horn crest), brushed-aluminum 6-dial fascia with crisp alpha cutouts and 4 corner hex bolts, proud glowing `AWD`/`BEAM` telltales, glare-clamped night LCD, rugged `CH 19` CB/GPS display, toggle switch pods, red/yellow air-brake knobs, A-pillar grab handles, and `FALLOFF_STANDARD` headlight beams (`140 m` range, feathered volumetric cones).
- **Anti-jitter smooth 60 FPS & principled steering** — 120→60 Hz `PoseSmoother` interpolation, `CameraSpringSmoother`, Ackermann geometry, Pacejka-lite tyre model, adaptive quality, browser frame generation, and a 60 FPS frame-rate lock.
- **Living traffic & cross-platform controls** — AI trucks/buses negotiate single-lane cliff roads with passing-bay yielding and cliff-tumble physics; interactive World Map, Touch Layout Editor, English-only Survival Guide, live keyboard remapping, and multi-touch wheel/pedals.
- Live build **v0.9.22** · **1,345 automated tests** (42 suites) + **live AAA cockpit QA (`0 console errors`)** · zero guardrails on cliff routes, by design.

### [Orbit AI](https://github.com/AryanChauhanDev/orbit-mac)

A fully automatic, zero-sudo macOS optimizer for Apple Silicon and Intel. Orbit monitors RAM, disk, battery, CPU, thermals, and network health, then acts only through cross-checked, reversible steps: safe junk and duplicate cleanup with Trash and undo, adaptive resource governance, DNS self-healing, latency baselines, and a local read-only dashboard. Built with Python standard library and SQLite, local-first, with no telemetry upload and no permanent background UI daemon. Protected applications are notify-only and are never force-closed.

### [CU Student Portal](https://github.com/AryanChauhanDev/cu-student-portal)

<img src="https://raw.githubusercontent.com/AryanChauhanDev/cu-student-portal/main/docs/screenshots/home.png" alt="CU Student Portal home screen" width="260" />

A native Android app (Kotlin, Jetpack Compose, Room) for Chandigarh University students. Attendance with safe-to-miss prediction, timetable, marks performance radar, results and CGPA progression, date sheet, notices, fees, hostel and mess modules, and a digital ID reference card — available offline after sync. Login happens only on the official CUIMS portal page; the app never reads, stores, or transmits the student's password. Unofficial and not affiliated with the university.

### [Sipp](https://github.com/AryanChauhanDev/sipp) · [Web preview](https://aryanchauhandev.github.io/sipp/)

<img src="https://raw.githubusercontent.com/AryanChauhanDev/sipp/main/assets/icon.png" alt="Sipp app icon" width="120" />

A hydration tracker for iPhone, Android, and the web (Expo, React Native, TypeScript) with a Skia liquid dashboard, drink logging, daily goals, history and insights, smart reminders, widgets, and Dynamic Island / Live Activities support on supported iPhones.

### [Omni AI](https://github.com/AryanChauhanDev/multi-ap)

A multi-provider AI workspace that brings cloud model providers and local Ollama workers into one web application: streaming chat, model selection and comparison, attachments, provider administration with server-side credentials, PostgreSQL persistence via Prisma, usage records, and Docker-based deployment. Provider availability depends on the credentials, region, plan, and quota configured for a deployment.

---

## GitHub stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=AryanChauhanDev&show_icons=true&theme=tokyonight&hide_border=true" alt="Aryan Chauhan GitHub stats" height="170" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AryanChauhanDev&layout=compact&theme=tokyonight&hide_border=true" alt="Most used languages" height="170" />

<img src="https://streak-stats.demolab.com/?user=AryanChauhanDev&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" />

</div>

---

## Tech stack

<div align="center">

<strong>Languages</strong><br />
<img src="https://skillicons.dev/icons?i=ts,js,py,kotlin,swift&theme=dark" alt="TypeScript, JavaScript, Python, Kotlin and Swift" />

<br /><br />
<strong>Game / 3D / Web</strong><br />
<img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,vite,threejs&theme=dark" alt="React, Next.js, Node.js, Vite and Three.js" /><br />
<img src="https://img.shields.io/badge/Babylon.js-CC292B?style=for-the-badge&logo=babylondotjs&logoColor=white" alt="Babylon.js" />
<img src="https://img.shields.io/badge/WebGL-990000?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL" />

<br /><br />
<strong>Apps</strong><br />
<img src="https://skillicons.dev/icons?i=androidstudio,apple&theme=dark" alt="Android and macOS" /><br />
<img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
<img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo / React Native" />

<br /><br />
<strong>Cloud / DevOps</strong><br />
<img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,githubactions,git,github,linux&theme=dark" alt="Docker, Kubernetes, AWS, GitHub Actions, Git, GitHub and Linux" />

</div>

**Languages:** TypeScript · JavaScript · Python · Kotlin · Swift
**Game/3D:** Babylon.js · Havok physics · WebGL · PWA
**Apps:** React · Next.js · React Native/Expo · Jetpack Compose · Android · macOS · Node.js · Vite
**Data/DevOps:** PostgreSQL · SQLite · Docker · Kubernetes · AWS/Cloud · Linux · Git · GitHub Actions · CI/CD · Cloud & DevOps (MCA focus)

## About

MCA (Cloud & DevOps) student at Chandigarh University. I like taking a product
from idea to a tested, documented, shipped build — and being honest about what
works, what doesn't, and what's next.

<div align="center">
<sub>Open to collaboration on game tech, AI systems and DevOps tooling.</sub>
</div>

