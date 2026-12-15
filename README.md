# 🔬 Immutable Infrastructure Lab & Dev Environment

This laboratory is the realization of an **Infrastructure as Code (IaC)** ecosystem, engineered to support complex software lifecycles with maximum reliability and security. It reflects over 20 years of technical expertise and institutional standards.

---

## 🛠️ Lab & Infrastructure (ASUS ROG Flow Z13)

<div align="center">
  <img src="11.jpeg" alt="Lab Setup 1" width="45%" />
  <img src="22.jpeg" alt="Lab Setup 2" width="45%" />
</div>

Synergy between high-end hardware and software for extreme multitasking:

* **Hardware:** ASUS ROG Flow Z13 (i9-12900H | 2TB NVMe)
* **Environment:** Multi-monitor array (6 screens) for high-density monitoring
* **Operating Systems:** Linux Specialist (Bazzite, NixOS, Arch, RHEL, Debian)
* **Core Focus:** Senior Full Stack Development, Network & Infrastructure

<div align="center">
  <img src="docs/evidence/armoury-crate-z13.png" alt="ASUS Armoury Crate showing the ROG Flow Z13, ROG Falchion Ace 75 HE and ROG Spatha X" width="90%" />
  <br><sub>Live telemetry from ASUS Armoury Crate: ROG Flow Z13 (i9-12900H · RTX 3050 Ti 4GB · 16GB LPDDR5) with ROG Falchion Ace 75 HE and ROG Spatha X.</sub>
</div>

---

## 🏗️ Technical Documentation Index

Navigate through the specialized layers of this laboratory:

### 🐧 System & Core Setup
* **[WSL2 Optimization](./docs/WSL2-SETUP.md):** Kernel tuning and performance for the i9 architecture.
* **[Architecture](./docs/architecture.md):** High-level design and Immutable Core (NixOS & Flakes) logic.
* **[Installation Guide](./docs/INSTALLATION.md):** Bootstrap procedure for environment replication.

### 📦 Stack & Dependencies
* **[Full Stack Inventory](./docs/STACK.md):** Detailed list of languages (Laravel/VILT), CLI tools, and binaries.
* **[Package Registry](./docs/PACKAGES.md):** Centralized index for [APT](./docs/packages-apt.txt), [NPM](./docs/packages-npm.txt), and [PIP](./docs/packages-pip.txt).

### 🐳 Infrastructure & Security
* **[Docker Strategy](./docs/DOCKER.md):** Orchestration standards for mission-critical Full Stack apps.
* **[Hardening & Security](./docs/HARDENING.md):** Defensive measures aligned with public-sector security practices.

---

## 🚀 Advanced Architecture Principles

### 1. Immutable Core & Determinism
Unlike mutable installations, this setup leverages **Nix Flakes** to ensure the environment remains identical across any hardware. Atomic rollbacks guarantee zero-downtime on configuration failures.

### 2. Orchestration & Virtualization
Optimization of the **WSL2 + Docker** virtualization layer. Fine-tuning of the network subsystem for low-latency and optimized filesystem access via **VirtioFS**.

### 3. Defense in Depth
Shaped by years of public-sector mission-critical work, defense is integrated into the design via the **Least Privilege Principle** and continuous change auditing.

---

## 🛡️ Professional Background

Senior Full Stack Developer · Network & Infrastructure Specialist with **20+ years in technology** — 14 of them at the **São Paulo State Military Police (PMESP)** (since 2012), building and running internal mission-critical systems. Full profile: [github.com/ramosbiro](https://github.com/ramosbiro) · [LinkedIn](https://www.linkedin.com/in/ramosbiro).
