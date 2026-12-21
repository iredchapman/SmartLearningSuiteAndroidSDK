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

A scale sends BLE advertisements. Use the scan APIs below. The SDK does not open a GATT connection to a scale. Call the control methods on the main thread after granting the BLE permissions in Section 1.3.

#### Pair and measure

- **Known MAC** — Use `vm.pairScale(mac)` to save a scale, then `vm.startScaleMeasurement()`. The shortcut `vm.scanScale(mac)` performs both steps. The MAC must be on the same allowlist used to parse advertisements. An invalid address leaves the existing pairing intact.
- **Nearby pairing** — `vm.startPairing(SportKitDevice.scale)` selects the first named scale with a valid, allowlisted frame and RSSI of at least −60 dBm by default. Pass `minRssi` to change that threshold. Observe `vm.pairingDevice` and `vm.pairedScaleAddress`, or call `vm.stopPairing()` to cancel. Pairing and measurement are separate scans. With several scales nearby, prefer a known MAC.
- **Measure** — Start the scan, then step on the scale. `startScaleMeasurement()` returns `true` when scanning starts or is already active, and `false` if pairing, permissions or Bluetooth are unavailable. A new scan clears the preceding reading. Repeating the call during a scan preserves its progress.
- **Finish** — The first stable reading of at least 0.5 kg locks the weight. The SDK waits up to 10 seconds for positive impedance. Repeated weight frames do not extend this deadline. Valid impedance, stepping off (less than 0.5 kg), or timeout stops the scan and retains the locked result. `vm.stopScaleMeasurement()` and the legacy `vm.stopScanScale()` stop manually. `vm.clearPairedScale()` also clears the saved device and reading.

```kotlin
// Each button represents a separate user action. Handle false by checking permissions,
// Bluetooth availability and the selected address.
Button(onClick = { vm.scaleProfile = ScaleProfile(175, 25, ScaleSex.male, athlete = false) }) {
    Text("Set profile")
}
Button(onClick = { vm.pairScale(mac) }) { Text("Save scale MAC") }
Button(onClick = { vm.startScaleMeasurement() }) { Text("Start measurement") }
Button(onClick = { vm.stopScaleMeasurement() }) { Text("Stop scan") }

val scale = vm.scaleData
Text(if (vm.isScaleMeasurementScanning) "Scanning" else "Stopped")
scale.weightDetails?.let { Text("Weight: ${ScaleDataProcessor.formatValue(it.kilograms)} kg") }
scale.lockedWeight?.let { Text("Locked: ${ScaleDataProcessor.formatValue(it.kilograms)} kg") }
scale.error?.let { Text(it) }
```

Scale results and kilogram callbacks are rounded to two decimal places. The SDK uses the original grams for composition calculations. Use `ScaleDataProcessor.formatValue(value)` for fixed-width decimals such as `9.30` and `1573.00`. Numeric fields keep their original types.

#### Reading and status

The HRM demo shows weight in kg, impedance in Ω and the device unit (`scale.unit`) in the measurement details.

| Source | Meaning |
| --- | --- |
| `vm.pairedScaleAddress`, `scale.peripheralName`, `scale.macAddress` | Persisted MAC and available device name |
| `vm.isScaleMeasurementScanning`, `vm.isScaleConnected` | Active scan and receipt of a valid advertisement from the paired scale during that scan. Both become false on stop. |
| `scale.weight`, `isStable` / `isFinalResult` | Reading in kg and stability. Legacy defaults are `0.0` and `false`. Use `weightDetails != null` to distinguish a reading from the initial state. |
| `isMeasuring`, `isMeasurementCompleted` | Weight is changing or has locked. A completed weight can still be waiting for impedance. |
| `weightDetails`, `lockedWeight` | Latest accepted and locked `ScaleWeight`. Includes `grams`, `kilograms`, `stable`, `kgDivision`, `lbDivision` and `eightElectrodes`. |
| `unit`, `impedance`, `lastUpdatedTime` | Display unit (`kg`, `lb`, `st`, `jin`), impedance in Ω and the local display time of the last accepted frame. The SDK always calculates in kg. |

For raw frame access, set `vm.scaleServiceDelegate`. `scaleFrameCallback` runs before the legacy `scaleWeightCallback` on a weight frame. `ScaleDataProcessor.parse` accepts the 12-byte payload or the complete manufacturer frame starting with `AC A0`. Android's `ScanRecord.getManufacturerSpecificData(0xA0AC)` strips the company ID.

#### Profile, composition and ratings

Set `vm.scaleProfile = ScaleProfile(height = 175, age = 25, sex = ScaleSex.male)`. Height is in cm (1–250), age in years (1–120), and sex is `male` or `female`. `athlete` defaults to `false`. Optional `bfaType = 1000` selects alternate subcutaneous-fat rating thresholds. Changing the profile immediately recalculates the existing reading. Assigning `null` clears its composition and ratings.

`scale.composition` requires a valid profile, weight (greater than zero and at most 262.143 kg) and impedance (1–65535 Ω). For a final reading use the locked weight. Missing or invalid inputs leave composition unavailable. The standalone `ScaleDataProcessor.calculate(weight, impedance, profile)` returns the same nullable `BodyComposition`.

| Unit | Fields on `BodyComposition` |
| --- | --- |
| kg | `weight`, `fatMass`, `muscleMass`, `skeletalMuscleMass`, `boneMass`, `proteinMass`, `waterMass`, `leanMass`, `standardWeight`, `standardFatMass`, `standardLeanMass` |
| % | `bodyFat`, `subcutaneousFat`, `muscleRate`, `skeletalMuscleRate`, `proteinRate`, `waterRate` |
| kg/m² | `bmi`, `standardBMI` |
| kcal/day | `bmr`, `standardBMR` |
| Level / years | `visceralFat` / `bodyAge` |

Use `scale.ratingDetail(metric)` or `composition.ratingDetail(metric)` for the measured value, current Case 11 rating and all intervals. Intervals are lower-inclusive and upper-exclusive. A `null` bound is open-ended. Use `ScaleMetric.title`, `unit` and `ScaleRating.rawValue` for display. The five labels are `Low`, `Normal`, `Excellent`, `High` and `Very High`.

```kotlin
scale.composition?.let { composition ->
    Text("BMI: ${ScaleDataProcessor.formatValue(composition.bmi)} · ${composition.bmiRating.rawValue}")
    Text("BMR: ${ScaleDataProcessor.formatValue(composition.bmr)} kcal/day")
}
scale.ratingDetail(ScaleMetric.boneMass)?.let { detail ->
    Text("${detail.metric.title}: ${ScaleDataProcessor.formatValue(detail.value)} ${detail.metric.unit} · ${detail.rating.rawValue}")
    for (range in detail.ranges) {
        Text("${range.name}: [${range.lowerBound ?: "−∞"}, ${range.upperBound ?: "+∞"})")
    }
}
```

Both models expose `weightRating`, `bmiRating`, `bodyFatRating`, `fatMassRating`, `subcutaneousFatRating`, `muscleRating`, `muscleMassRating`, `skeletalMuscleRating`, `boneRating`, `proteinRating`, `proteinMassRating`, `waterRating`, `waterMassRating`, `visceralFatRating` and `bodyAgeRating`. `ScaleData` returns `null` until composition exists. Skeletal muscle rate has no rating or ranges below age 18. Lean mass, skeletal muscle mass, BMR and standard references have no rating. These are SDK reference thresholds.

For weight-only estimates, `scale.toBMI(height, scale.weight)`, `scale.toBodyFat(height, age, gender)` and `scale.healthStatus(height)` use a separate two-decimal BMI calculation. Use the profile's `sex.name` for `gender`. Do not substitute these estimates or the legacy fixed thresholds in `ScaleRatings` for impedance-based results.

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

Use `vm.heartRateMonitorData` for the current belt. Call the control methods on the main thread with BLE permissions granted. BLE queries update the model asynchronously. Wait for each reply before sending the next configuration command.

#### Pair, connect and record

- For a known address use `vm.connectHeartRateMonitor(mac)`. After successful data subscription the SDK remembers the MAC for `vm.connectPairedHeartRateBelt()`. Standard heart-rate notifications can work without the private command channel.
- For nearby pairing call `vm.startPairing(SportKitDevice.heartRateBelt)`. The first matching `CL831-` name must have a numeric suffix in 100000–999999 after stripping leading zeros and non-digits. The default `minRssi` is −60 dBm. Pairing saves the address and name. Start the connection separately.
- `vm.pairingDevice` identifies the active pairing scan. `vm.stopPairing()` cancels it. Only one SportKit pairing scan runs at a time. Stop the current belt connection or scale measurement before pairing another device of that type. Cancel pairing when leaving the screen.
- `vm.connectPairedHeartRateBelt()` returns whether a connection attempt started. Observe `isConnecting`, `isConnected`, `commandsReady` and `error` for its outcome. A private command requires a writable characteristic with no-response support and successful subscription to the private notifications.
- Use `vm.disconnectHeartRateMonitor(mac)` to disconnect and `vm.clearPairedHeartRateBelt()` to forget the belt. `vm.pairedHeartRateBeltAddress` is nullable.

```kotlin
val hr = vm.heartRateMonitorData
Button(onClick = { vm.connectHeartRateMonitor(mac) }) { Text("Connect") }
Button(onClick = { vm.connectPairedHeartRateBelt() }) { Text("Reconnect") }
Button(onClick = { hr.macAddress?.let(vm::disconnectHeartRateMonitor) }) { Text("Disconnect") }
Button(enabled = hr.commandsReady, onClick = { vm.syncDeviceTime(java.util.Date()) }) {
    Text("Sync UTC time")
}
Text("Heart rate: ${hr.heartrate ?: "—"} bpm")
Text("Battery: ${hr.batteryPercentage ?: "—"}%")
Text("Steps: ${hr.liveStepCount ?: "—"} · ${hr.liveDistance ?: "—"} km · ${hr.liveCalories ?: "—"} kcal")
hr.error?.let { Text(it) }
```

Sync the clock when the command channel is ready, before collecting timestamped records. The SDK does not write settings automatically. If a command fails, check `hr.error` and `hr.commandsReady`. A full queue leaves the connection intact. An immediate GATT write failure closes the link and retains the write error.

| Field | Meaning |
| --- | --- |
| `peripheralName`, `macAddress`, `modelNumber`, `softwareRevision` | Device identity and available firmware information |
| `heartrate`, `batteryPercentage` | Nullable BPM and battery percentage. Legacy `heartRate` and `batteryPercent` default to zero. Use `hasHeartRate` and `hasBattery` to distinguish missing values. |
| `liveStepCount`, `liveDistance`, `liveCalories` | Steps, km (raw ÷ 100) and kcal (raw ÷ 10) from live activity notifications |
| `lastUpdatedTime` | Local display time. Device and history timestamps use UTC seconds. |

`vm.startHeartRateRecording()` clears the previous recording on a connected belt and samples the latest available BPM once per second. `vm.stopHeartRateRecording()` or disconnection ends sampling. Observe `isMeasuring`, `isMeasurementCompleted` and `heartrateArray`. Each `HeartRateBeltArrayModel` has a `date` and `heartrate`.

`recordedSeconds()` counts collected samples. `minHeartRate()`, `maxHeartRate()` and `averageHeartRate()` return `null` for an empty recording. The average is rounded to two decimals after division. `totalHeartrate()` now returns a 64-bit `Long`. Recompile consumers and change explicitly typed `Int` totals to `Long` to retain the full range.

#### Clock and settings

| Control methods on `vm` | Reply fields on `hr` |
| --- | --- |
| `syncDeviceTime(java.util.Date())`, `requestDeviceTime()` | `deviceTimestamp` is a decimal UTC Unix seconds string. Reading the time can also return the alert type. |
| `setHeartRateBeltUserInfo(info)`, `requestHeartRateBeltUserInfo()` | `userInfoSetConfirmed` for a write, `userInfo` for an explicit read |
| `setHeartRateBeltAlertType(type)`, `requestHeartRateBeltAlertType()` | `alertType` is `HeartRateBeltAlertType.ageBased` (1), `customRange` (0), or `null` for unknown values. `alertTypeRawValue` retains the byte. The read also updates `deviceTimestamp`. |
| `setOffWristShutdownTime(minutes)`, `requestOffWristShutdownTime()` | `offWristShutdownMinutes` (0–255) and `offWristShutdownWasSet` indicating a write response |
| `setHeartRateGoal(goal, max, min)`, `requestHeartRateGoal()` | `goalHeartRate`, `maxAlertHeartRate`, `minAlertHeartRate` in BPM. The SDK clamps each argument to 0–255. Validate the order in the calling app. |
| `resetHeartRateBelt()` | Destructive reset (`0xF3`). Ask the user to confirm first. The protocol has no completion acknowledgement. |

```kotlin
val info = HeartRateBeltUserInfo(age = 26, sex = 0, weightKilograms = 108, heightCentimeters = 175)
Button(enabled = hr.commandsReady, onClick = { vm.setHeartRateBeltUserInfo(info) }) {
    Text("Write profile")
}
Button(enabled = hr.commandsReady, onClick = { vm.requestHeartRateBeltUserInfo() }) {
    Text("Read profile")
}
Text("Write confirmation: ${if (hr.userInfoSetConfirmed == true) "received" else "unconfirmed"}")
Button(enabled = hr.commandsReady, onClick = { vm.setHeartRateGoal(goal = 120, max = 140, min = 100) }) {
    Text("Set heart-rate goal")
}
```

Age, weight in kg and height in cm must fit one byte (0–255). Sex is 0 for female or 1 for male. The protocol sends zeros in the phone-number field, which may overwrite an existing number. `setHeartRateBeltUserInfo` returns `false` for invalid inputs or an unavailable command channel. A `true` result means the command was scheduled. The SDK resets `userInfoSetConfirmed` to `null` and sets it to `true` upon receiving `0x04`. Read the profile explicitly to update `userInfo`.

#### Offline history

**Request heart-rate time slices only after the workout.** Each `requestHeartRateHistoryTimestamps()` call splits the current section on the belt and may lose several seconds of data. Avoid polling it during recording.

| Query on `vm` | Result on `hr` |
| --- | --- |
| `requestSevenDayActivityHistory()` | `sevenDayActivityHistory` contains the latest record per UTC timestamp in descending order. Each has `timestamp`, `stepCount`, `caloriesRaw` and `calories` in kcal. Watch `isReadingSevenDayHistory` and `error`. Duplicate requests are ignored while reading. Timeout is 15 seconds. |
| `getFiveMinuteStepHistory()` | `fiveMinuteStepHistory` contains `timestamp` and `stepCount` as unsigned four-byte values represented by `Long`. |
| `requestButtonPressHistoryTimestamps()` | `buttonPressHistoryTimestamps` contains decimal UTC Unix seconds strings. |
| `requestHeartRateHistoryTimestamps()` | `heartRateHistoryTimestamps` contains distinct decimal UTC Unix seconds strings. |
| `requestHeartRateHistory(timestamp)` | Pass one of those decimal strings. `heartRateHistoryByTimestamp` pairs each `HH:mm:ss` UTC key with its BPM string in packet order. Keys omit the date. Preserve insertion order across midnight. |

```kotlin
Button(enabled = hr.commandsReady && !hr.isReadingSevenDayHistory,
    onClick = { vm.requestSevenDayActivityHistory() }) { Text("Read seven days") }
hr.sevenDayActivityHistory?.forEach { day ->
    Text("${day.timestamp}: ${day.stepCount} steps · ${day.calories} kcal")
}
Button(enabled = hr.commandsReady && !hr.isMeasuring,
    onClick = { vm.requestHeartRateHistoryTimestamps() }) { Text("Read time slices") }
hr.heartRateHistoryTimestamps?.forEach { seconds ->
    Button(enabled = hr.commandsReady, onClick = { vm.requestHeartRateHistory(seconds) }) {
        Text(seconds)
    }
}
hr.heartRateHistoryByTimestamp?.forEach { (utc, bpm) -> Text("$utc UTC · $bpm BPM") }
```

A `null` history means no successful reply has arrived. An empty collection means the device returned no records. The lower-level `HeartrateProfile.makeReadHeartRateHistoryCommand` accepts eight hexadecimal digits. The public `BleViewModel` method performs that conversion for you.
