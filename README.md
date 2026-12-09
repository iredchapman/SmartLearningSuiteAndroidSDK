---
name: smart-learning-suite-android-sdk
description: "Provides integration patterns, API specifications, and Kotlin code snippets for iREd HealthKit BLE module in Android applications. Use this skill when pairing, connecting, disconnecting, controlling, or collecting data from iRED Bluetooth health and sports devices: thermometer/體溫計, oximeter/血氧儀 (SpO2, pulse), blood pressure monitor/血壓計 (pressure, systolic, diastolic), scale/體重秤/體重磅 (weight), jump rope/跳繩 (count, time, modes), and heart rate monitor/心率帶 (BPM). Guides event callback handling, reactive state management via BleViewModel, data models, QR code MAC pairing, optional nearby BLE device discovery, and Android Jetpack Compose setup."
---

# iREd BLE Module Android SDK Integration Guide

This document guides you through integrating the iREd series of Bluetooth Low Energy (BLE) health and fitness devices into an Android project using Jetpack Compose and ViewModel.

---

## 1. Setup & Configuration

### 1.1 AndroidManifest Permission Configuration

Add the required Bluetooth, location, and camera (for QR scanning) permissions to `AndroidManifest.xml`:

```xml
<!-- Bluetooth permissions (compatible with Android 12+ and earlier versions) -->
<uses-permission android:name="android.permission.BLUETOOTH_SCAN" android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<uses-permission android:name="android.permission.BLUETOOTH_ADVERTISE" />
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />

<!-- Location permissions (required for scanning BLE on Android 11 and below) -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

<!-- Camera permission required for QR code scanning -->
<uses-permission android:name="android.permission.CAMERA" />
```

### 1.2 Gradle Dependency Configuration

1. Configure the JitPack repository in **settings.gradle.kts**:
```kotlin
dependencyResolutionManagement {
    repositories {
        mavenCentral()
        maven { url = uri("https://jitpack.io") }
    }
}
```

2. Add dependencies and dynamic version caching in **app/build.gradle.kts**:
```kotlin
plugins {
    id("org.jetbrains.kotlin.plugin.compose") // Required when enabling Compose on Kotlin 2.0+
}

dependencies {
    // iREd BLE SDK
    implementation("com.github.iredchapman:SmartLearningSuiteAndroidSDK:+")
    // Compose & ViewModel
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.4")
    implementation("androidx.activity:activity-compose:1.9.3")
    // ZXing QR code scanning library
    implementation("com.journeyapps:zxing-android-embedded:4.3.0")
}

configurations.all {
    resolutionStrategy.cacheDynamicVersionsFor(0, "seconds")
}
```

### 1.3 Permission Request & ViewModel Initialization

> **Note**: SDK calls are encapsulated within `BleViewModel`. Below is the basic Compose code for permission requests and ViewModel initialization:

```kotlin
import android.Manifest
import android.app.Application
import android.os.Build
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.remember
import androidx.compose.ui.platform.LocalContext
import androidx.lifecycle.ViewModelProvider
import androidx.lifecycle.viewmodel.compose.viewModel
import hk.ired.com.smartlearningsuite.BleViewModel

val context = LocalContext.current
val vm: BleViewModel = viewModel(
    factory = ViewModelProvider.AndroidViewModelFactory.getInstance(context.applicationContext as Application)
)

// Request permissions dynamically
val permissions = remember {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        arrayOf(Manifest.permission.BLUETOOTH_SCAN, Manifest.permission.BLUETOOTH_CONNECT, Manifest.permission.CAMERA)
    } else {
        arrayOf(Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.ACCESS_COARSE_LOCATION, Manifest.permission.CAMERA)
    }
}

val permissionLauncher = rememberLauncherForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) {}
LaunchedEffect(Unit) {
    permissionLauncher.launch(permissions)
}
```

### 1.4 General QR Code Scanning for MAC Address

For all six device types, obtain the 17-character MAC address by scanning the hardware QR code below. Nearby BLE device selection (Section 1.5) is an optional convenience, not a required part of integration; do not add it unless the app needs or requests a device-discovery picker.

```kotlin
import android.widget.Toast
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import com.journeyapps.barcodescanner.ScanContract
import com.journeyapps.barcodescanner.ScanOptions

var mac by remember { mutableStateOf("") }
val barcodeLauncher = rememberLauncherForActivityResult(ScanContract()) { result ->
    result.contents?.takeIf { Regex("^([0-9A-Fa-f]{2}[:-])*([0-9A-Fa-f]{2})$").matches(it) }?.let {
        mac = it.uppercase()
    } ?: Toast.makeText(context, "Scan result is not a valid MAC address", Toast.LENGTH_SHORT).show()
}

// Trigger QR code scan
fun scanDeviceQr() {
    barcodeLauncher.launch(ScanOptions().apply {
        setDesiredBarcodeFormats(ScanOptions.QR_CODE)
        setPrompt("Please scan device QR code")
        setBeepEnabled(false)
        setOrientationLocked(false)
    })
}
```

### 1.5 Optional Nearby BLE Device Selection

Nearby BLE device selection is optional. The standard integration can use **Scan QR Code** alone; do not implement a nearby-device picker by default or treat it as a prerequisite. Add this option only when the app specifically wants users to discover and select devices without scanning a QR code.

If the picker is needed, implement it in the integrating app using Android's `BluetoothLeScanner.startScan` with a dedicated `ScanCallback`; the SDK's `BleViewModel` scan callback does not expose a discovery list. Start only after Bluetooth is enabled and the BLE permissions in Section 1.3 are granted. A BLE-only flow does not require `CAMERA` permission or ZXing; omit them if QR scanning is not offered.

Filter results for the current device type using `result.scanRecord?.deviceName ?: result.device.name`. All name comparisons are **case-insensitive**; ignore unnamed and nonmatching devices:

| Device type | Name filter | Match rule |
| :--- | :--- | :--- |
| rope | `qn-rope` | Contains |
| hrm | `cl831-` | Contains |
| scale | `aaa002` | Contains |
| BPM | `AOJ-30B` or `iREd_BPM` | Equals either name |
| thermometer | `ired_therm` or `aoj-20a` | Equals either name |
| oximeter | `ired_oxi` or `aoj-70b` | Equals either name |

- Show each matching device's name and `result.device.address`, deduplicated by MAC. Handle both `onScanResult` and `onBatchScanResults`, and update the UI on the main thread.
- On selection, set the current screen's `mac = result.device.address.uppercase()`, persist it **per device type** (e.g. in `SharedPreferences`), and restore it when reopening that screen. Stop the picker scan and close the list. Keep the existing **Connect** or **Scan & Read** buttons, passing this saved `mac` to the same `vm.connect...` or `vm.scanScale(mac)` calls in Section 2.
- Stop scanning with the same callback on selection, dismissal, screen disposal, or a short timeout (e.g. 10 seconds). Handle scan failure and no results with a retry option. Stop discovery before starting the SDK's connection/scale scan.

---

## 2. Device Integration Examples

### 2.1 Thermometer

#### Operations & UI Calls
```kotlin
// Scan, Connect & Disconnect
Button(onClick = { scanDeviceQr() }) { Text("Scan QR Code") }
Button(onClick = { vm.connectThermometer(mac) }) { Text("Connect") }
Button(onClick = { vm.disconnectThermometer(mac) }) { Text("Disconnect") }

// Data Readout
Text("Connection State: ${vm.thermometerData.isConnected}")
Text("Temperature: ${vm.thermometerData.temperature} °C")
Text("Mode: ${vm.thermometerData.modeString}") // "Adult Forehead", "Child Forehead", "Ear Canal", "Object"
Text("Battery: ${vm.thermometerData.batteryPercent}%")
Text("Last Updated: ${vm.thermometerData.lastUpdatedTime}")
```

#### Data Model
```kotlin
data class ThermometerData(
    val isConnected: Boolean = false,
    val temperature: Double = 0.0,  // Temperature reading (°C)
    val mode: Int = 0,             // Mode code: 1-4 correspond to "Adult Forehead", "Child Forehead", "Ear Canal", "Object"
    val modeString: String = "",   // Mode description ("Adult Forehead", "Child Forehead", "Ear Canal", "Object")
    val batteryPercent: Int = 0,   // Battery level percentage
    val lastUpdatedTime: String = ""
)
```

---

### 2.2 Oximeter

> 💡 **Recommended Measurement Duration**: **10–15 seconds**. Stay still during measurement to ensure stable and accurate readings.

#### Operations & UI Calls
```kotlin
// Scan, Connect & Disconnect
Button(onClick = { scanDeviceQr() }) { Text("Scan QR Code") }
Button(onClick = { vm.connectOximeter(mac) }) { Text("Connect") }
Button(onClick = { vm.disconnectOximeter(mac) }) { Text("Disconnect") }

// Data Readout
Text("Connection State: ${vm.oximeterData.isConnected}")
Text("Pulse Rate: ${vm.oximeterData.pulse} bpm")
Text("SpO2: ${vm.oximeterData.spo2}%")
Text("Perfusion Index (PI): ${vm.oximeterData.pi}")
Text("Battery: ${vm.oximeterData.battery}%")
Text("Last Updated: ${vm.oximeterData.lastUpdatedTime}")
```

#### Data Model
```kotlin
data class OximeterData(
    val isConnected: Boolean = false,
    val pulse: Int = 0,                       // Pulse rate (bpm)
    val spo2: Int = 0,                        // Blood oxygen saturation (%)
    val pi: Double = 0.0,                     // Perfusion Index (PI, e.g. 1.5)
    val pulseData: List<Byte> = emptyList(),  // Pulse waveform raw data
    val battery: Int = 0,                     // Battery level percentage (%)
    val lastUpdatedTime: String = ""
)
```

---

### 2.3 Blood Pressure Monitor

> 💡 **Data Stage Explanation**:
> - **Intermediate Reading (In-progress)**: During inflation/deflation, reports real-time cuff pressure (`pressure`) and pulse fluctuation (`pulseStatus`).
> - **Final Measurement**: Upon completion, reports systolic pressure (`systolic`), diastolic pressure (`diastolic`), final pulse rate (`pulse`), and irregular pulse flag (`irregularPulse`).

#### Operations & UI Calls
```kotlin
// Scan, Connect & Disconnect
Button(onClick = { scanDeviceQr() }) { Text("Scan QR Code") }
Button(onClick = { vm.connectBpm(mac) }) { Text("Connect") }
Button(onClick = { vm.disconnectBpm(mac) }) { Text("Disconnect") }

// Data Readout
Text("Connection State: ${vm.bpmData.isConnected}")
Text("Real-time Cuff Pressure: ${vm.bpmData.pressure} mmHg") // In-progress pressure
Text("Systolic Pressure: ${vm.bpmData.systolic} mmHg")        // Final measurement
Text("Diastolic Pressure: ${vm.bpmData.diastolic} mmHg")      // Final measurement
Text("Pulse Rate: ${vm.bpmData.pulse} bpm")
Text("Irregular Pulse: ${if (vm.bpmData.irregularPulse == 1) "Arrhythmia Detected" else "Normal"}")
Text("Last Updated: ${vm.bpmData.lastUpdatedTime}")
```

#### Data Model
```kotlin
data class BpmData(
    val isConnected: Boolean = false,
    val pressure: Int = 0,         // Real-time cuff pressure during measurement (mmHg)
    val pulseStatus: Int = 0,      // Pulse fluctuation status
    val systolic: Int = 0,         // Systolic blood pressure (mmHg)
    val diastolic: Int = 0,        // Diastolic blood pressure (mmHg)
    val pulse: Int = 0,            // Pulse rate (bpm)
    val irregularPulse: Int = 0,   // Irregular pulse flag (0: Normal, 1: Irregular)
    val lastUpdatedTime: String = ""
)
```

---

### 2.4 Scale

> 💡 **Key Note**: The scale transmits data via **BLE Broadcast (Advertising)**. No GATT connection/disconnection is required; simply start scanning to read real-time weight.

#### Operations & UI Calls
```kotlin
// Scan / Stop Scan
Button(onClick = { scanDeviceQr() }) { Text("Scan QR Code") }
Button(onClick = { vm.scanScale(mac) }) { Text("Scan & Read") }
Button(onClick = { vm.stopScanScale {} }) { Text("Stop Scan") }

// Data Readout
Text("Weight: ${vm.scaleData.weight} kg")
Text("Stability State: ${if (vm.scaleData.isStable) "Locked (Final Result)" else "Measuring..."}") // corresponds to isFinalResult
Text("Last Updated: ${vm.scaleData.lastUpdatedTime}")
```

#### Data Model
```kotlin
data class ScaleData(
    val weight: Double = 0.0,       // Weight reading (kg)
    val isStable: Boolean = false,  // Whether reading is stable/final (corresponds to isFinalResult)
    val lastUpdatedTime: String = ""
)
```

---

### 2.5 Jump Rope

#### Mode and Status Enumerations

| Field | Values & Meanings |
| :--- | :--- |
| **mode** | `0`: Free Mode (setting=0) \| `1`: Time Mode (setting=seconds) \| `2`: Count Mode (setting=count) |
| **status** | `0`: Not jumping \| `1`: Jumping \| `2`: Paused \| `3`: Finished |
| **batteryLevel** | `0`: 0–5% \| `1`: 6–25% \| `2`: 26–50% \| `3`: 51–75% \| `4`: 76–100% |

#### Operations & UI Calls
```kotlin
// Scan, Connect & Disconnect
Button(onClick = { scanDeviceQr() }) { Text("Scan QR Code") }
Button(onClick = { vm.connectRope(mac) }) { Text("Connect") }
Button(onClick = { vm.disconnectRope(mac) }) { Text("Disconnect") }

// Mode Settings (0=Free Mode, 1=Time Mode, 2=Count Mode)
Button(onClick = { vm.ropeSetMode(0, 0) }) { Text("Free Mode") }
Button(onClick = { vm.ropeSetMode(1, 60) }) { Text("Time Mode (60s)") }
Button(onClick = { vm.ropeSetMode(2, 100) }) { Text("Count Mode (100 reps)") }

// Data Readout (Formatted by default)
Text("Connection State: ${vm.ropeData.isConnected}")
Text("Jump Count: ${vm.ropeData.count}")
Text("Mode: ${listOf("Free Mode", "Time Mode", "Count Mode").getOrElse(vm.ropeData.mode) { "Unknown" }}")
Text("Status: ${listOf("Not jumping", "Jumping", "Paused", "Finished").getOrElse(vm.ropeData.status) { "Unknown" }}")
Text("Target Setting: ${vm.ropeData.setting}")
Text("Battery Level: ${listOf("0-5%", "6-25%", "26-50%", "51-75%", "76-100%").getOrElse(vm.ropeData.batteryLevel) { "Unknown" }}")
Text("Elapsed Time: ${"%02d:%02d".format(vm.ropeData.time / 60, vm.ropeData.time % 60)}")
Text("Last Updated: ${vm.ropeData.lastUpdatedTime}")
```

#### Data Model
```kotlin
data class RopeData(
    val isConnected: Boolean = false,
    val lastUpdatedTime: String = "",
    val count: Int = 0,         // Jump count
    val mode: Int = 0,          // Mode code (0: Free Mode, 1: Time Mode, 2: Count Mode)
    val status: Int = 0,        // Status code (0: Not jumping, 1: Jumping, 2: Paused, 3: Finished)
    val setting: Int = 0,       // Target value (seconds or count)
    val batteryLevel: Int = 0,  // Battery level (0: 0-5%, 1: 6-25%, 2: 26-50%, 3: 51-75%, 4: 76-100%)
    val time: Int = 0           // Elapsed time (seconds)
)
```

---

### 2.6 Heart Rate Monitor

#### Operations & UI Calls
```kotlin
// Scan, Connect & Disconnect
Button(onClick = { scanDeviceQr() }) { Text("Scan QR Code") }
Button(onClick = { vm.connectHeartRateMonitor(mac) }) { Text("Connect") }
Button(onClick = { vm.disconnectHeartRateMonitor(mac) }) { Text("Disconnect") }

// Data Readout
Text("Connection State: ${vm.heartRateMonitorData.isConnected}")
Text("Heart Rate: ${vm.heartRateMonitorData.heartRate} bpm")
Text("Battery: ${vm.heartRateMonitorData.batteryPercent}%")
Text("Last Updated: ${vm.heartRateMonitorData.lastUpdatedTime}")
```

#### Data Model
```kotlin
data class HeartRateMonitorData(
    val isConnected: Boolean = false,
    val lastUpdatedTime: String = "",
    val heartRate: Int = 0,         // Heart rate (bpm)
    val batteryPercent: Int = 0     // Battery level percentage (%)
)
```
