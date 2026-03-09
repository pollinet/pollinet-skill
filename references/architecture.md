# Pollinet Architecture

Deep-dive into Pollinet's layered architecture, covering both the Flutter plugin and the Kotlin/Android native SDK.

## System Overview

```
┌─────────────────────────────────────────────────┐
│  Host App                                       │
│                                                 │
│  Path A: Flutter app                            │
│    └── pollinet_flutter (Dart MethodChannel)     │
│          └── PollinetPlugin.kt (bridge)          │
│                │                                │
│  Path B: Kotlin/Android native app              │
│    └── PolliNetSDK (direct Kotlin API)           │
│                │                                │
├────────────────┼────────────────────────────────┤
│                ▼                                │
│  pollinet-android SDK (shared native layer)     │
│    ├── PolliNetSDK.kt         (high-level API)  │
│    ├── PolliNetFFI.kt         (JNI → Rust)      │
│    ├── BleService.kt          (BLE foreground)  │
│    ├── KeystoreManager.kt     (key storage)     │
│    └── workers/                                 │
│        ├── RetryWorker.kt                       │
│        └── CleanupWorker.kt                     │
├─────────────────────────────────────────────────┤
│  Rust Core (via JNI/FFI)                        │
│    ├── Transaction building (Solana)            │
│    ├── Nonce management                         │
│    ├── Fragmentation / reassembly               │
│    ├── Queue management                         │
│    └── Protocol state machine                   │
└─────────────────────────────────────────────────┘
```

Both paths converge on the same native `pollinet-android` SDK. The Flutter plugin is a thin MethodChannel wrapper; Kotlin apps call `PolliNetSDK` directly.

## Distribution Channels

| Platform | Package | How to Add |
|----------|---------|------------|
| Flutter | `pollinet_flutter` | `pubspec.yaml` dependency (local path or git) |
| Kotlin/Android native | `pollinet-android` | JitPack: `com.github.pollinet:pollinet-android:TAG` |

## Layer Details

### 1. Flutter Plugin (`pollinet_flutter`)

**File:** `pollinet-flutter/lib/pollinet_sdk.dart`

The Dart-side API is a single static class `PollinetSdk` that communicates with native code via Flutter's `MethodChannel('pollinet_sdk')`. Every method maps 1:1 to a Kotlin handler in the plugin.

Data types (`SdkConfig`, `CachedNonceData`, `MetricsSnapshot`, etc.) are Dart classes with `toMap()` / `fromMap()` serialization for MethodChannel transport.

**Only relevant for Flutter apps.** Kotlin native apps skip this layer entirely.

### 2. Kotlin Bridge (`PollinetPlugin`)

**File:** `pollinet-flutter/android/src/main/kotlin/xyz/pollinet/sdk/flutter/PollinetPlugin.kt`

Implements `FlutterPlugin` and `ActivityAware`. Key responsibilities:
- Registers MethodChannel handler
- Manages `BleService` binding via Android `ServiceConnection`
- Uses `CompletableDeferred<BleService>` to handle async service binding
- Routes all MethodChannel calls to the native `PolliNetSDK` and `BleService`
- Handles permission requests via `ActivityCompat`
- Runs SDK operations on `CoroutineScope(Dispatchers.Main)` with coroutines

**Service lifecycle (Flutter path):**
1. Plugin attaches to activity
2. Binds to `BleService` (Android foreground service)
3. On `initialize()`, creates `PolliNetSDK` instance with config
4. SDK + BleService work together for full functionality

**Only relevant for Flutter apps.** Kotlin native apps bypass this and talk to `PolliNetSDK` directly.

### 3. Native Android SDK (`pollinet-android`)

This is the shared layer used by both Flutter and Kotlin apps.

**Core files in `pollinet/pollinet-android/pollinet-sdk/`:**

#### `PolliNetSDK.kt`
Main SDK class. Kotlin apps instantiate this directly; Flutter apps access it through the plugin.

Provides:
- Initialization and configuration
- Transaction building (delegates to Rust)
- Queue management
- Metrics collection

**Flutter uses:** static-like access via MethodChannel → plugin → SDK instance
**Kotlin uses:** `val sdk = PolliNetSDK.initialize(config).getOrThrow()` → call instance methods

#### `PolliNetFFI.kt`
JNI bridge to the Rust core library. Loads the native `.so` library and declares external functions. The Rust library handles:
- Solana transaction serialization
- Nonce account creation and caching
- Fragment/reassembly protocol
- Queue persistence (SQLite or file-based)
- Protocol state machine

#### `BleService.kt`
Android foreground service for BLE operations:
- **Scanning**: Discovers nearby Pollinet devices
- **Advertising**: Makes this device visible to the mesh
- **GATT Server/Client**: Exchanges fragment data
- **Automatic reconnection**: Maintains mesh connectivity
- Runs as a foreground service with notification (required for background BLE on modern Android)

**Flutter:** `PollinetPlugin` handles binding automatically via `PollinetServiceBridge`
**Kotlin:** App must bind `BleService` manually:
```kotlin
val intent = Intent(context, BleService::class.java)
context.startForegroundService(intent)
context.bindService(intent, serviceConnection, Context.BIND_AUTO_CREATE)
```

#### `BootReceiver.kt`
`BroadcastReceiver` that auto-starts BleService on device boot, ensuring the mesh stays active.

#### Workers
- `RetryWorker.kt` — WorkManager job for retrying failed submissions with backoff
- `CleanupWorker.kt` — Periodic cleanup of stale fragments and expired items

### 4. BLE Mesh Protocol

The mesh protocol is the heart of Pollinet. Here's how a transaction traverses the network:

```
Device A (offline sender)
  │
  ├── 1. Create & sign transaction (using cached nonce)
  ├── 2. Fragment into BLE-sized packets (~512 bytes each)
  ├── 3. Queue fragments in outbound queue
  ├── 4. BLE advertise + send fragments to nearby devices
  │
  ▼
Device B (relay node, may also be offline)
  │
  ├── 5. Receive fragments via BLE GATT
  ├── 6. Reassemble transaction from fragments
  ├── 7. If has internet: submit to Solana RPC
  │     If offline: re-fragment and relay to next hop
  ├── 8. On successful submission: queue confirmation
  │
  ▼
Device A (or any device in range)
  │
  └── 9. Receive confirmation via BLE mesh
```

**How the pieces fit together:**

| Component | Role | Runs how? |
|-----------|------|-----------|
| `BleService` | BLE scanning, advertising, GATT server/client | Autonomous Android foreground service |
| `pushInbound()` | Feeds received BLE bytes into Rust reassembly engine | Called by `BleService` on GATT read |
| `nextOutbound()` | Pulls next frame from Rust outbound buffer | Called by `BleService` when ready to send |
| `tick(nowMs)` | Retry scheduling, timeout expiration, flushing ready frames | Called periodically by host app (1-8s) |

`tick()` is **not** the core transport driver. BLE I/O and fragment reassembly happen via `BleService` + `pushInbound`/`nextOutbound`. `tick()` is the housekeeping timer: without it, failed submissions won't retry, timed-out fragments won't be cleaned, and ready outbound frames may not flush promptly.

## Integration Comparison

| Concern | Flutter | Kotlin Native |
|---------|---------|---------------|
| SDK access | `PollinetSdk.initialize()` (static) | `PolliNetSDK.initialize(config)` (returns instance) |
| BleService | Auto-managed by plugin | Must bind manually as foreground service |
| Permissions | `PollinetSdk.requestPermissions()` | `ActivityCompat.requestPermissions()` directly |
| Battery opt | `PollinetSdk.requestBatteryOptimization()` | `PowerManager.isIgnoringBatteryOptimizations()` |
| tick() | `Timer.periodic` calling static method | `CoroutineScope.launch` with `delay` loop |
| Error handling | `try/catch PollinetException` | `Result.onFailure { }` / `.getOrThrow()` |
| Data types | Dart classes with `toMap()`/`fromMap()` | Kotlin `@Serializable` data classes |
| BootReceiver | Declared in plugin manifest | Must declare in app's `AndroidManifest.xml` |

## Key Design Decisions

### Why Nonce Accounts?
Standard Solana transactions expire (~90 seconds). Offline transactions may take hours or days to reach the blockchain via BLE mesh. Durable nonce accounts make transactions valid indefinitely until the nonce is consumed.

### Why MethodChannel (not Dart FFI)?
The native SDK requires Android service binding (BleService), permission handling, and WorkManager integration — all Android-specific APIs that require a Kotlin bridge. Direct Dart FFI would bypass these. Kotlin native apps avoid this layer entirely.

### Why Foreground Service?
Android kills background BLE operations aggressively. A foreground service with notification ensures the mesh stays active. Battery optimization exemption further improves reliability.

### Why Rust Core?
Solana transaction serialization, cryptographic operations, and protocol state machine logic benefit from Rust's performance and safety guarantees. The Rust core is shared across both Flutter and Kotlin integration paths via JNI/FFI.

## File Quick Reference

| What | Where |
|------|-------|
| **Flutter plugin** | |
| Dart SDK API | `pollinet-flutter/lib/pollinet_sdk.dart` |
| Dart tests | `pollinet-flutter/test/pollinet_sdk_test.dart` |
| Kotlin MethodChannel handler | `pollinet-flutter/android/src/.../PollinetPlugin.kt` |
| Kotlin service bridge | `pollinet-flutter/android/src/.../PollinetServiceBridge.kt` |
| **Native Android SDK** | |
| SDK entry point | `pollinet/pollinet-android/pollinet-sdk/src/.../PolliNetSDK.kt` |
| Rust FFI bridge | `pollinet/pollinet-android/pollinet-sdk/src/.../PolliNetFFI.kt` |
| BLE service | `pollinet/pollinet-android/pollinet-sdk/src/.../BleService.kt` |
| Key storage | `pollinet/pollinet-android/pollinet-sdk/src/.../KeystoreManager.kt` |
| Demo app (Kotlin) | `pollinet/pollinet-android/app/src/.../MainActivity.kt` |
