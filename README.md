# `oc` v1.0.0 — Quick Start (Linux)

### 1. Download
Download **`oc-user-kit-1.0.0.zip`** and **`SHA256SUMS.txt`** from the [Releases](https://github.com/neurohil/oc/releases/latest) page.

### 2. Verify Integrity (Optional)
```bash
sha256sum -c SHA256SUMS.txt
```

### 3. Extract
```bash
sudo apt install -y p7zip-full   # if 7z is not installed
7z x oc-user-kit-1.0.0.zip
```
Enter the password provided privately when prompted.

### 4. Launch
```bash
cd *-user-kit
./start_lab.sh
```
