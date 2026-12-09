<div align="center">

<!-- Animated 360° Crimson Eclipse Castle Banner (Blender EEVEE Next) -->
<a href="https://ashu999gold-dot.github.io">
  <img src="./assets/crimson-castle-360.webp" width="100%" alt="Ashutosh Kumar — 360° Crimson Eclipse Citadel Banner"/>
</a>

<!-- Fluid Typing Animation -->
<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2400&pause=800&color=0891B2&center=true&vCenter=true&width=700&lines=Mechanical+Engineering+%40+IIT+Gandhinagar;Artificial+Intelligence+(AI)+Minor;Robotics%2C+MuJoCo+Dynamics+%26+Sim-to-Real;Full-Stack+Architect+%26+Interactive+WebGL;Building+Intelligent+Systems+from+First+Principles." alt="Animated Role Titles"/>

<br/>

<!-- Quick Navigation Action Badges -->
<a href="https://ashu999gold-dot.github.io">
  <img src="https://img.shields.io/badge/ENTER%20PORTFOLIO-00F5FF?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Portfolio"/>
</a>
<a href="https://orbitlab-eight.vercel.app/">
  <img src="https://img.shields.io/badge/ORBITLAB%203D%20SIMULATOR-10B981?style=for-the-badge&logo=three.js&logoColor=white" alt="OrbitLab"/>
</a>
<a href="https://linkedin.com/in/ashutosh-kumar-61bb1a379">
  <img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:kumar.ashutosh@iitgn.ac.in">
  <img src="https://img.shields.io/badge/CAMPUS%20MAIL-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>

<br/><br/>

<!-- Profile Visitors Counter -->
<img src="https://komarev.com/ghpvc/?username=ashu999gold-dot&label=SYSTEM%20VISITORS&color=8A2BE2&style=flat-square" alt="System Visitors"/>

</div>

---

## `> SYSTEM.INFO`

```yaml
identity:
  name: Ashutosh Kumar
  institution: Indian Institute of Technology Gandhinagar (IITGN)
  degree: B.Tech in Mechanical Engineering
  minor: Artificial Intelligence (AI)
  status: Active Engineering & Autonomous Development

core_focus:
  - Continuum & Multibody Robotics (MuJoCo, QP-CBF, RRT-Connect, Sim-to-Real)
  - Computational Mechanics & Symplectic Numerical Simulators (Velocity Verlet, SI Engine)
  - Applied Artificial Intelligence & Autonomous Agents (PyTorch, Google Gemini API)
  - High-Performance Web Applications & 3D Interactive Graphics (React 19, TypeScript, Three.js)

engineering_doctrine:
  - First Principles: Physics and mathematics ground all architectural decisions.
  - Mathematical Rigor: Symplectic phase-space preservation over naive numerical approximations.
  - Fluid Interaction: High computational fidelity paired with seamless visual design.
```

👋 **Hello, World!** I am an engineering undergraduate at **IIT Gandhinagar**, working at the cross-section of **Mechanical Engineering**, **Artificial Intelligence**, **Robotics Simulation**, and **Modern Full-Stack Web Architecture**.

Whether computing multi-joint momentum transfer for humanoid robotics in **MuJoCo**, preserving Hamiltonian energy invariants in orbital mechanics with **symplectic integrators**, or deploying student utility platforms on the web, I focus on building systems that are mathematically rigorous, performant, and intuitive to use.

---

## `> FEATURED_PROJECTS`

<details open>
<summary><b>⚡ Flagship Engineering & Scientific Simulations</b> — <i>Click to expand/collapse</i></summary>

<br/>

<table>
<tr>
<td colspan="2" valign="top">

### 🦾 [Continuum Manipulator — Obstacle-Aware Tendon-Driven Robotics](https://github.com/ashu999gold-dot/continuum-manipulator)

**Full-Stack 2-Segment Continuum Arm: MuJoCo Digital Twin, Hybrid QP-CBF Control & Sim-to-Real Hardware**

- **Physics & Morphology**: 2-segment 3D spatial continuum arm (4 bending DOFs, 320 mm total length) modeled as a 16-link Pseudo-Rigid-Body backbone in **MuJoCo 4.1+** (with interactive **MuJoCo Studio**), driven by 6 unilateral pulling-only Dyneema tendons (`forcerange=[-35, 0]`).
- **Hybrid Obstacle-Aware Control**: Combines a 4D curvature-space **RRT-Connect** global planner with a 50 Hz **OSQP Whole-Body QP-CBF** local safety filter enforcing clearance across all 16 spacer disks.
- **Visual Shape Fusion & Sim-to-Real**: Dual-camera 3D marker triangulation fused via Gauss-Newton complementary estimation, sharing a unified `DeviceLayer` abstraction with 6× **Feetech STS3215** servos and parametric 3D-printable CAD + BOM.

`MUJOCO 4.1+` `PYTHON` `OSQP` `QP-CBF` `RRT-CONNECT` `OPENCV` `FEETECH STS3215` `PYTEST`

<br/>

📂 [**GitHub Repository**](https://github.com/ashu999gold-dot/continuum-manipulator)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🪐 [ORBITLAB — 3D Two-Body Gravitational Simulator](https://github.com/ashu999gold-dot/OrbitLab)

**Interactive Orbital Mechanics & Symplectic Numerical Laboratory**

- Scientifically rigorous 3D celestial simulator solving the mutual Newtonian two-body problem in pure SI units.
- Implements a 2nd-order, time-reversible **kick-drift-kick Velocity Verlet** symplectic integrator that preserves phase-space volume and guarantees bounded energy conservation (`|ΔE/E| < 0.05%`).
- Models dynamic center-of-mass barycentric coordinates (demonstrates Earth's mantle barycenter at `4,671 km` and zero-momentum binary dances).
- Real-time telemetry dashboard measuring instantaneous vector accelerations, Vis-Viva energy invariants, and conic orbit classification (`e < 1`, `e = 1`, `e > 1`).
- Verified by **24 automated Vitest unit tests** and accompanied by a complete 5-minute Full HD demonstration video.

`REACT 19` `TYPESCRIPT` `THREE.JS` `R3F` `VELOCITY VERLET` `TAILWIND` `VITEST`

<br/>

🔗 [**Launch Live Simulator**](https://orbitlab-eight.vercel.app/) &nbsp;|&nbsp; 📂 [**GitHub Repository**](https://github.com/ashu999gold-dot/OrbitLab)

</td>
<td width="50%" valign="top">

### 🤖 [Unitree G1 Humanoid Robot: Bimanual Dynamic Simulation](https://github.com/ashu999gold-dot/humanoid_robot)

**Autonomous Bimanual Throwing & Compliant Catching in MuJoCo**

- Physically accurate continuous multibody dynamic simulation of an authentic **Unitree G1 Humanoid** (47 rigid bodies, 43 active DoFs) in **MuJoCo 3.14**.
- **100% Pure Contact Dynamics**: Zero weld constraints, zero position teleportation, zero velocity injection (`qvel`). Launch velocity arises strictly from multi-joint momentum transfer and Coulomb friction.
- Unconstrained 3D parabolic projectile flight governed by pure gravity with analytical trajectory agreement error `< 0.4 mm`.
- Predictive ballistic interception with active joint impedance damping and compliant finger cradle grasping without ball rebound.

`MUJOCO 3.14` `PYTHON 3.12` `ROBOTICS` `RIGID-BODY DYNAMICS` `NUMPY` `SCIPY`

<br/>

📂 [**GitHub Repository**](https://github.com/ashu999gold-dot/humanoid_robot)

</td>
</tr>
</table>

</details>

<br/>

<details open>
<summary><b>🚀 Production Web & AI Platforms</b> — <i>Click to expand/collapse</i></summary>

<br/>

<table>
<tr>
<td width="50%" valign="top">

### 🛰️ CampusRadar

**Pan-India Student Opportunity Discovery Platform**

- Curated intelligence hub empowering Indian college students to discover authentic, verified internships, fellowships, scholarships, and hackathons.
- Features real-time categorization, automated deadline tracking, and source verification to eliminate misinformation.

`NEXT.JS` `TYPESCRIPT` `SUPABASE` `TAILWIND CSS`

</td>
<td width="50%" valign="top">

### 📅 [SlotSync (TimetabX)](https://timetabx.lovable.app)

**Intelligent Timetable Generator for IIT Gandhinagar**

- Algorithmic schedule builder that resolves multi-course slot constraints, detects time clashes, and automates course selection for IITGN students.
- Generates conflict-free personalized schedules with one-click ICS calendar export.

`REACT` `TYPESCRIPT` `SUPABASE` `TAILWIND`

<br/>

🔗 [**Launch Live Project**](https://timetabx.lovable.app)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 AI Advisor for Students

**AI-Powered Academic & Productivity Command Center**

- Context-aware student assistant providing personalized curriculum planning, workload balancing, and intelligent study scheduling.
- Integrates Google Gemini API for automated task decomposition and actionable academic roadmaps.

`REACT` `TYPESCRIPT` `GEMINI API` `FIREBASE`

</td>
<td width="50%" valign="top">

### 🍽️ [IITGN Digital Mess Menu](https://iitgn-mess-menu.lovable.app)

**Campus Dining Schedule & Dietary Portal**

- Interactive campus utility providing real-time meal timings, nutritional awareness, and daily dining schedules across all hostel mess facilities at IIT Gandhinagar.
- High-contrast, responsive mobile-first interface with zero latency.

`REACT` `TAILWIND CSS` `VITE`

<br/>

🔗 [**Open Digital Menu**](https://iitgn-mess-menu.lovable.app)

</td>
</tr>
</table>

</details>

<br/>

<details>
<summary><b>⚡ Creative Tech, Game AI & Audio Systems</b> — <i>Click to expand/collapse</i></summary>

<br/>

<table>
<tr>
<td width="50%" valign="top">

### 🎵 PULSE — Real-Time Music Visualizer

**Audio-Reactive Frequency Spectrum Synthesizer**

- High-fps browser-based audio engine extracting FFT frequency bins via Web Audio API.
- Dynamic radial particle bursts, audio-reactive bloom effects, and customizable waveform visualization modes rendered on hardware-accelerated 2D Canvas.

`JAVASCRIPT` `WEB AUDIO API` `HTML5 CANVAS`

</td>
<td width="50%" valign="top">

### 🐍 AlphaSnake — Competitive Game AI

**Autonomous Strategic Snake Bot**

- Heuristic-driven game AI implementing Breadth-First Search (BFS) pathfinding, Voronoi territory partitioning, and lookahead opponent trap avoidance.
- Optimizes survival time and board domination against multi-bot competition.

`PYTHON` `GRAPH ALGORITHMS` `VORONOI SEARCH` `HEURISTICS`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🃏 [UNO Card Game Engine](https://ashu999gold-dot.github.io/uno-card-game/)

**Interactive Browser-Based Multiplayer Simulation**

- Complete client-side implementation of the classic UNO card game, including color-matching mechanics, action card penalties, and intelligent rule-based AI bots.
- Features smooth card dealing animations and interactive audio effects.

`HTML5` `CSS3` `JAVASCRIPT`

<br/>

🎮 [**Play UNO Online**](https://ashu999gold-dot.github.io/uno-card-game/)

</td>
<td width="50%" valign="top">

### 🌌 [Personal 3D Portfolio](https://ashu999gold-dot.github.io)

**Interactive WebGL Digital Environment**

- Experimental portfolio exploring interactive 3D camera controls, spatial lighting, dynamic cursor interactions, and fluid motion design.
- Showcases engineering projects and interactive experiments in one seamless experience.

`THREE.JS` `VITE` `CSS3` `MODERN WEBGL`

<br/>

🔗 [**Explore 3D Portfolio**](https://ashu999gold-dot.github.io)

</td>
</tr>
</table>

</details>

---

## `> TECH_STACK`

<div align="center">

#### LANGUAGES
<p align="center">
  <img src="https://skillicons.dev/icons?i=python,c,cpp,ts,js,java,html,css&theme=dark" alt="Languages"/>
</p>

#### ROBOTICS, SIMULATION & MACHINE LEARNING
<p align="center">
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn&theme=dark" alt="AI & ML Frameworks"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/MuJoCo-4.1+-0A84FF?style=for-the-badge&logo=google&logoColor=white" alt="MuJoCo"/>
  <img src="https://img.shields.io/badge/OSQP-QP--CBF%20Control-7C3AED?style=for-the-badge" alt="OSQP"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy"/>
  <img src="https://img.shields.io/badge/Symplectic%20Physics-Verlet-10B981?style=for-the-badge" alt="Verlet"/>
  <img src="https://img.shields.io/badge/Gemini%20API-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini"/>
</p>

#### FRONTEND, 3D GRAPHICS & CREATIVE WEB
<p align="center">
  <img src="https://skillicons.dev/icons?i=threejs,react,nextjs,tailwind,vite,redux&theme=dark" alt="Frontend & Graphics"/>
</p>

#### BACKEND, DATABASES & CLOUD
<p align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,supabase,firebase,mysql,flask,django&theme=dark" alt="Backend & Cloud"/>
</p>

#### DEV TOOLS, TESTING & DEPLOYMENT
<p align="center">
  <img src="https://skillicons.dev/icons?i=git,github,githubactions,linux,bash,vercel,vscode,figma&theme=dark" alt="Tools"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Vitest-Automated%20Testing-FCC72B?style=for-the-badge&logo=vitest&logoColor=black" alt="Vitest"/>
  <img src="https://img.shields.io/badge/Playwright-E2E%20Automation-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright"/>
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" alt="FFmpeg"/>
</p>

</div>

---

## `> GITHUB_METRICS`

<div align="center">

<!-- GitHub Streak Stats -->
<img src="https://github-readme-streak-stats.herokuapp.com/?user=ashu999gold-dot&theme=tokyonight&background=070B19&border=1E293B&stroke=00F5FF&ring=00F5FF&fire=FF00C8&currStreakLabel=00F5FF" width="75%" alt="GitHub Streak Stats"/>

</div>

---

## `> CONNECT_WITH_ME`

<div align="center">

<a href="https://ashu999gold-dot.github.io">
  <img src="https://img.shields.io/badge/PORTFOLIO-00F5FF?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Portfolio"/>
</a>
<a href="https://linkedin.com/in/ashutosh-kumar-61bb1a379">
  <img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="https://instagram.com/its__ashuhere">
  <img src="https://img.shields.io/badge/INSTAGRAM-FF00C8?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
</a>
<a href="mailto:kumar.ashutosh@iitgn.ac.in">
  <img src="https://img.shields.io/badge/IITGN%20MAIL-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="IITGN Email"/>
</a>
<a href="mailto:ashu999gold@gmail.com">
  <img src="https://img.shields.io/badge/PERSONAL%20MAIL-8A2BE2?style=for-the-badge&logo=gmail&logoColor=white" alt="Personal Email"/>
</a>

<br/><br/>

```
[SYSTEM STATUS]: HIGH-FIDELITY EXECUTION ACTIVE // CODE • CREATE • EXPERIMENT
```

<!-- Animated Cyberpunk Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:070B19,30:1E1B4B,65:4338CA,85:8A2BE2,100:00F5FF&height=120&section=footer" width="100%" alt="Cyberpunk Footer"/>

</div>
