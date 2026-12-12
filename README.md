# `ocircuit` v1.0.0 — Binary User Kit Distribution

**Version:** 1.0.0 | **Author:** Luciano Silva  
**Platform:** Linux `x86_64` (Python 3.12)

This repository distributes the compiled, ready-to-run **`ocircuit` v1.0.0 User Kit** for bio-hybrid olfactory computing (`OFPU -> THPU <-> COPU` BPU, Digital MaxOne HD-MEA, `DualChamberALI`, x86 SBC FSM & Four-Step Training, Sipeed Tang Mega 138K Pro HIL, `Analytical`/`PomPy` plumes, and 3D UAV autonomous odor search).

> **Access Notice:** The release archive (`ocircuit-user-kit-1.0.0.zip`) is encrypted with **AES-256**. Please use the password provided privately by the author.

---

## Contents of the User Kit

- `configs/` — Editable YAML configuration files (`bpu_spec.yaml`, `training_spec.yaml`, `plume_env.yaml`)
- `data/` — Empirical olfactory receptor (`14` receptors) and odorant panel (`100` compounds / `89` active) datasets
- `artifacts/` — Pre-trained `.bpu.h5` binary checkpoints for immediate validation and UAV flights
- `notebooks/` — 10 complete, executed educational Jupyter notebooks (`01` through `10`)
- `docs/` — Offline static HTML documentation (`docs/index.html`)
- `wheels/` — Native compiled Linux `.so` Python wheel (`ocircuit-1.0.0-cp312-cp312-linux_x86_64.whl`)
- `start_lab.sh` — One-command virtual environment setup and JupyterLab launcher

---

## Quick Start (Linux)

### 1. Download the Release Archive & Checksum
Download **`ocircuit-user-kit-1.0.0.zip`** and **`SHA256SUMS.txt`** from the [Releases](https://github.com/neurohil/bpurelease/releases/latest) page.

### 2. Verify Integrity (Optional)
```bash
sha256sum -c SHA256SUMS.txt
```

### 3. Extract the AES-256 Encrypted Archive
Because the archive uses **AES-256** encryption, extract it with `7z` (recommended on Linux):
```bash
sudo apt install -y p7zip-full   # if 7z is not yet installed
7z x ocircuit-user-kit-1.0.0.zip
```
Enter the password provided by the author when prompted.

### 4. Launch the Lab Environment
```bash
cd ocircuit-user-kit
./start_lab.sh
```
This script creates an isolated local `.venv`, installs the compiled `ocircuit` wheel and JupyterLab, sets `OCIRCUIT_DATA_DIR`, and opens the 10 interactive notebooks.

To browse the offline documentation, open `ocircuit-user-kit/docs/index.html` in any web browser.
