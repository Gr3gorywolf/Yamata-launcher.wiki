

This page explains how to prepare your development environment to build Yamata Launcher from source.

Yamata uses **FVM (Flutter Version Management)** to ensure a consistent Flutter version across environments. The project intentionally uses a **specific Flutter version that may not be the latest**, so using FVM is strongly recommended.

---

# Requirements

Yamata Launcher uses:

- Flutter **3.22.0**
- Stable channel
- Managed through **FVM**

Using the exact version is important to avoid build issues or plugin incompatibilities.

---

# Installing FVM

FVM allows you to install and manage multiple Flutter versions on the same machine.

Official installation guide:

https://fvm.app/docs/getting_started/installation

### Quick Install (Dart)

If you have Dart installed:

```bash
dart pub global activate fvm
````

Then add Dart global binaries to your PATH (if not already configured).

Verify installation:

```bash
fvm --version
```

---

# Repository Setup

Clone the repository:

```bash
git clone https://github.com/Gr3gorywolf/yamata-launcher.git
cd yamata-launcher
```

Install the Flutter version used by the project:

```bash
fvm use 3.22.0
```

This command will:

* Download Flutter 3.22.0
* Create a local `.fvm` configuration
* Ensure the project always uses the correct version

---

# Using Flutter Through FVM

Instead of running `flutter` directly, use:

```bash
fvm flutter pub get
fvm flutter run
```

You can also verify the version:

```bash
fvm flutter --version
```

---

# Install Dependencies

After setting the Flutter version:

```bash
fvm flutter pub get
```

---

# Desktop Platform Setup

## Windows

Requirements:

* Windows 10 or later
* Visual Studio 2022

  * Desktop development with C++
  * Windows SDK

Enable support:

```bash
fvm flutter config --enable-windows-desktop
```

Verify:

```bash
fvm flutter doctor
```

---

## macOS

Requirements:

* macOS 12 or later
* Xcode (latest)
* Command Line Tools

Install tools:

```bash
xcode-select --install
```

Enable support:

```bash
fvm flutter config --enable-macos-desktop
```

Verify:

```bash
fvm flutter doctor
```

---

## Linux (Ubuntu 22.04 recommended)

Install dependencies:

```bash
sudo apt-get update
sudo apt-get install -y \
  clang cmake ninja-build pkg-config \
  libgtk-3-dev liblzma-dev libstdc++-12-dev \
  python3 python3-pip patchelf \
  libfuse2 libayatana-appindicator3-dev
```

Enable support:

```bash
fvm flutter config --enable-linux-desktop
```

Verify:

```bash
fvm flutter doctor
```

---

# Android Setup

Requirements:

* Android Studio
* Android SDK
* JDK 17

Verify:

```bash
fvm flutter doctor
```

---

## Android Signing (Release Builds)

To build Android release versions, create a signing configuration.

### 1. Create a keystore

Example:

```bash
keytool -genkey -v -keystore release.keystore -keyalg RSA -keysize 2048 -validity 10000 -alias release
```

Place the file in:

```
android/release.keystore
```

---

### 2. Create `android/key.properties`

Create the file:

```
android/key.properties
```

Example:

```
storePassword=YOUR_STORE_PASSWORD
keyPassword=YOUR_KEY_PASSWORD
keyAlias=release
storeFile=release.keystore
```

---

# Running the Application

Desktop:

Windows

```bash
fvm flutter run -d windows
```

macOS

```bash
fvm flutter run -d macos
```

Linux

```bash
fvm flutter run -d linux
```

Android:

```bash
fvm flutter devices
fvm flutter run -d android
```

---

# Building (Optional)

Windows

```bash
fvm flutter build windows
```

macOS

```bash
fvm flutter build macos
```

Linux

```bash
fvm flutter build linux
```

Android

```bash
fvm flutter build apk
```

---

# Troubleshooting

Check environment:

```bash
fvm flutter doctor
```

Common issues:

* Using system Flutter instead of FVM → always use `fvm flutter`
* Desktop platform disabled → run `fvm flutter config --enable-<platform>-desktop`
* Android build fails → verify JDK 17 and SDK configuration


