# KYROSHIX

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=22&duration=3500&pause=1200&color=AAAAAA&center=true&vCenter=true&width=760&lines=Independent+Software+Developer;Operating+Systems+%26+Systems+Research;Hardware+%26+Software+Compatibility;Building+Beyond+Boundaries" alt="Independent software developer — operating systems, systems research and hardware compatibility" />
</p>

<p align="center">
  <strong>INDEPENDENT SOFTWARE DEVELOPMENT</strong>
  <br />
  Operating Systems · Systems Engineering · Hardware Compatibility
</p>

<p align="center">
  <a href="https://github.com/kyroshixcorp-sudo">
    <img src="https://img.shields.io/badge/GitHub-242424?style=flat-square&logo=github&logoColor=white" alt="GitHub profile" />
  </a>
  <a href="https://kyroshix.github.io">
    <img src="https://img.shields.io/badge/Website-555555?style=flat-square&logo=googlechrome&logoColor=white" alt="Personal website" />
  </a>
  <img src="https://img.shields.io/badge/Focus-Systems%20Engineering-777777?style=flat-square" alt="Systems engineering" />
</p>

---

## 01. ABOUT

### Engineering beyond boundaries.

I'm Kyroshix, an independent developer interested in the foundations of computing: operating systems, low-level software, hardware interfaces and cross-platform compatibility.

I work on experimental projects that explore how software behaves below its user interface — from runtime environments and system libraries to graphical toolkits, drivers and microkernel-based operating-system concepts.

My approach is hands-on: investigate the behavior, isolate the problem, understand the underlying system and document the solution.

---

## 02. ENGINEERING INTERESTS

| Area | Focus |
|---|---|
| **Operating Systems** | System architecture, kernel interfaces, microkernels and runtime environments |
| **Systems Development** | C, C++, Rust, system libraries, debugging and build systems |
| **Compatibility Engineering** | Framework integration, APIs, binary formats and cross-platform execution |
| **Graphics & Hardware** | GPU architecture, graphics stacks, driver research and hardware interfaces |
| **Reverse Engineering** | Binary analysis, dynamic linking, symbol resolution and runtime investigation |
| **AI & Real-Time Applications** | Voice processing, computer vision, persistent memory and OSC integration |

---

## 03. SELECTED ENGINEERING PROJECTS

The projects below represent the areas I currently spend time exploring: software compatibility, graphical systems, GPU research, real-time applications and operating-system architecture.

### KYROSHIX-REEF
<sub>SOFTWARE COMPATIBILITY · RUNTIME INVESTIGATION · CUTEFISH OS</sub>

Shims and scripts for running macOS applications on Cutefish OS through Reef.

A central debugging effort documented in this repository concerns a race condition in the Cutefish Toolkit's icon theme handling. The fix adds synchronization around the theme collection to prevent concurrent access from corrupting the heap — a problem identified while investigating Vivaldi startup crashes.

**Focus:** runtime behavior, framework integration, concurrency debugging and compatibility.

[Repository ↗](https://github.com/kyroshixcorp-sudo/reef-src) · [Related toolkit ↗](https://github.com/kyroshixcorp-sudo/cutefish-toolkit)

### Cutefish Toolkit
<sub>WAYLAND · SKIA · GLES · UI INFRASTRUCTURE</sub>

A graphical toolkit for the Cutefish desktop and its Wayland compositor. It uses Skia rendering on GLES and provides retained views, text layout, controls and frame-paced animation.

My work around this codebase includes investigating and fixing toolkit behavior that affects application stability in the Reef environment.

**Focus:** graphical infrastructure, rendering, concurrency and desktop integration.

[Repository ↗](https://github.com/kyroshixcorp-sudo/cutefish-toolkit)

### Vermilion-XTX-Experimental
<sub>AMD RDNA 3 · NAVI 31 · GRAPHICS DRIVER RESEARCH</sub>

An experimental, noncommercial macOS graphics-acceleration project targeting the AMD Radeon RX 7900 XTX.

The work explores GPU configuration, the 24 GB VRAM layout, initialization and recovery behavior, security hardening and driver stability.

**Development status:** experimental. The project documents offline compilation and regression checks; physical RX 7900 XTX validation and a supported end-user installation package are not yet available.

[Repository ↗](https://github.com/kyroshixcorp-sudo/Vermilion-XTX-Experimental)

### KYROSHIX-Remastered
<sub>REAL-TIME AI · VRCHAT · ROCm · DOCKER</sub>

A VRChat-oriented AI application with voice interaction, player and face tracking, OSC integration and a control WebUI.

The repository documents a Python-based bot, a Node.js messaging service, persistent SQLite memory, local retrieval components and an AMD ROCm/PyTorch execution environment.

**Focus:** real-time interaction, AI integration, persistent application state and GPU-enabled deployment.

[Repository ↗](https://github.com/kyroshixcorp-sudo/KYROSHIX-Remastered)

### NeptuneOS
<sub>OPERATING SYSTEM CONCEPTS · WINDOWS NT · seL4</sub>

An experimental project exploring a Windows NT personality on top of the seL4 microkernel.

The concept is centered on operating-system abstractions, system interfaces and the architectural work involved in bringing a different system personality to a microkernel environment.

[Repository ↗](https://github.com/kyroshixcorp-sudo/NeptuneOS)

---

## 04. TECHNOLOGY STACK

**Programming languages**

<p>
  <img src="https://img.shields.io/badge/C-303030?style=flat-square&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B-303030?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Rust-303030?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Python-303030?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-303030?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript" />
  <img src="https://img.shields.io/badge/TypeScript-303030?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Shell-303030?style=flat-square&logo=gnubash&logoColor=white" alt="Shell" />
</p>

**Platforms and systems**

<p>
  <img src="https://img.shields.io/badge/Linux-303030?style=flat-square&logo=linux&logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/macOS-303030?style=flat-square&logo=apple&logoColor=white" alt="macOS" />
  <img src="https://img.shields.io/badge/Windows-303030?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Wayland-303030?style=flat-square&logo=wayland&logoColor=white" alt="Wayland" />
</p>

**Tools and technologies**

<p>
  <img src="https://img.shields.io/badge/Git-303030?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/CMake-303030?style=flat-square&logo=cmake&logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/Docker-303030?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/LLVM-303030?style=flat-square&logo=llvm&logoColor=white" alt="LLVM" />
</p>

Additional tools: GDB · Ghidra · QEMU/KVM · Skia · GLES · ROCm · Mach-O · ELF · OSC

---

## 05. GITHUB ACTIVITY

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kyroshixcorp-sudo&show_icons=true&hide_border=true&include_all_commits=true&rank_icon=github&bg_color=0D1117&title_color=FFFFFF&icon_color=AAAAAA&text_color=C9D1D9" height="165" alt="GitHub profile statistics" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kyroshixcorp-sudo&layout=compact&hide_border=true&bg_color=0D1117&title_color=FFFFFF&text_color=C9D1D9" height="165" alt="Most used programming languages" />
</p>

---

## 06. CONNECT

I'm interested in operating systems, compatibility layers, graphics infrastructure and experimental software.

Explore the repositories to follow the development process, technical investigations and ongoing experiments.

<p align="center">
  <a href="https://github.com/kyroshixcorp-sudo">
    <img src="https://img.shields.io/badge/EXPLORE%20GITHUB-242424?style=for-the-badge&logo=github&logoColor=white" alt="Explore GitHub" />
  </a>
  <a href="https://kyroshix.github.io">
    <img src="https://img.shields.io/badge/PERSONAL%20WEBSITE-555555?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Personal website" />
  </a>
</p>

---

<p align="center">
  <strong>KYROSHIX</strong>
  <br />
  <sub>Independent Software Development · Systems Research · Engineering</sub>
  <br /><br />
  <em>"A melhor forma de prever o futuro é construí-lo."</em>
</p>
