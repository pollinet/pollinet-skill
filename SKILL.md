---
name: pollinet-sdk
description: "Build and integrate the Pollinet SDK for offline Solana transaction propagation over BLE mesh networks. Use pollinet-flutter for Flutter apps or pollinet-android (JitPack) for Kotlin/Android native apps. TRIGGER when: code imports `pollinet_flutter/pollinet_sdk.dart` or `xyz.pollinet.sdk`, user asks about offline transactions, BLE mesh networking, nonce accounts for durable transactions, transaction fragmentation, or Pollinet SDK integration. Also trigger when working on files in pollinet-flutter/ or pollinet-android/ directories. DO NOT TRIGGER for general Solana RPC calls, standard Flutter BLE plugins, or non-Pollinet transaction handling."
---

# Pollinet SDK

Pollinet enables Solana transactions to propagate through a BLE (Bluetooth Low Energy) mesh network of Android devices, allowing transactions to reach the blockchain even when the sender is offline or has limited connectivity.

## Platform Detection

Before reading code examples, determine which platform the user is working in:

- `*.dart`, `pubspec.yaml` → **Flutter** — use `pollinet_flutter` plugin
- `*.kt`, `*.java`, `build.gradle.kts` (no `pubspec.yaml`) → **Kotlin/Android native** — use `pollinet-android` via JitPack

Key API differences:

| | Flutter (`pollinet_flutter`) | Kotlin (`pollinet-android`) |
|---|---|---|
| Class | `PollinetSdk` (static methods) | `PolliNetSDK` (instance, created via `initialize()`) |
| Async | `Future<T>` | `suspend fun` returning `Result<T>` |
| Errors | Throws `PollinetException` | `Result.failure(PolliNetException)` |
| BLE service | Managed automatically by plugin | Must bind `BleService` manually |
| Import | `pollinet_flutter/pollinet_sdk.dart` | `xyz.pollinet.sdk.*` |

## Architecture Overview

```
┌──────────────────────────────────────────────┐
│  Host App                                    │
│    Flutter (via pollinet_flutter plugin)      │
│    OR Kotlin native (via JitPack)            │
├──────────────────────────────────────────────┤
│  pollinet-android SDK                        │
│    PolliNetSDK.kt → PolliNetFFI.kt → Rust   │
│    BleService.kt (foreground service)        │
└──────────────────────────────────────────────┘
```

**Two distribution channels:**
- **Flutter apps** → `pollinet-flutter` plugin (Dart + Kotlin bridge via MethodChannel)
- **Kotlin/Android native** → `pollinet-android` SDK via JitPack

For detailed architecture, see [references/architecture.md](references/architecture.md).

## Core Concepts

### 1. Nonce Accounts (Durable Transactions)

Standard Solana transactions expire after ~60-90 seconds (blockhash TTL). Pollinet uses **durable nonce accounts** to create transactions that never expire — essential for offline use where submission may happen hours/days later.

- **Prepare while online**: `prepareOfflineBundle()` creates nonce accounts on-chain and caches their data locally
- **Use while offline**: `createUnsignedOfflineTransaction()` builds transactions using cached nonce data
- Each nonce is single-use; prepare enough for your expected offline transaction volume

### 2. BLE Mesh Transport

Transactions are fragmented into BLE-sized packets, broadcast to nearby devices, and relayed hop-by-hop until one device with internet submits to the blockchain.

The transport layer has three cooperating parts:
- **`BleService`** (runs autonomously) — handles BLE scanning, advertising, GATT server/client, and peer connectivity
- **`pushInbound()` / `nextOutbound()`** — the data exchange bridge between `BleService` and the Rust core. `pushInbound()` feeds received BLE data into the reassembly engine; `nextOutbound()` pulls the next frame to transmit
- **`tick(nowMs)`** — periodic housekeeping: handles retry scheduling, timeout expiration, and flushes ready outbound frames. **Must be called periodically** (every 1-8 seconds). Without it, retries stall and timed-out fragments are never cleaned up

### 3. Queue System

Four queues manage transaction lifecycle:
- **Outbound**: Signed transactions waiting for BLE broadcast
- **Received**: Transactions reassembled from BLE fragments, awaiting RPC submission
- **Confirmation**: Submission results to relay back to the originator
- **Retry**: Failed submissions with exponential backoff

## Integration Checklist

### Flutter Apps (`pollinet-flutter`)

1. Add `pollinet_flutter` dependency (local path or git)
2. Set `minSdk = 29` in `android/app/build.gradle.kts`
3. Request BLE permissions at runtime (`BLUETOOTH_SCAN`, `BLUETOOTH_ADVERTISE`, `BLUETOOTH_CONNECT`)
4. Initialize SDK with `SdkConfig(rpcUrl: ...)` — RPC is required for transaction creation
5. Start periodic `tick()` timer — retries and timeouts won't work without it
6. Request battery optimization exemption for background BLE operation

### Kotlin/Android Native Apps (JitPack)

1. Add JitPack repository to `settings.gradle.kts`:
   ```kotlin
   dependencyResolutionManagement {
       repositories {
           maven { url = uri("https://jitpack.io") }
       }
   }
   ```
2. Add dependency in `build.gradle.kts`:
   ```kotlin
   dependencies {
       implementation("com.github.pollinet:pollinet-android:TAG")
   }
   ```
3. Set `minSdk = 29`
4. Request BLE permissions at runtime
5. Initialize `PolliNetSDK` with config
6. Bind and start `BleService` (foreground service)
7. Call `tick()` periodically for retry/timeout housekeeping

## SDK Initialization

### Flutter

```dart
import 'package:pollinet_flutter/pollinet_sdk.dart';
import 'dart:async';

final config = SdkConfig(
  rpcUrl: 'https://api.devnet.solana.com',
  enableLogging: true,
  storageDirectory: '/path/to/storage',
);

await PollinetSdk.initialize(config: config);

Timer.periodic(const Duration(seconds: 1), (_) async {
  try {
    await PollinetSdk.tick();
  } catch (e) {
    // tick errors are non-fatal
  }
});
```

### Kotlin

```kotlin
import xyz.pollinet.sdk.*

val config = SdkConfig(
    rpcUrl = "https://api.devnet.solana.com",
    enableLogging = true,
    storageDirectory = "/path/to/storage",
)

val sdk = PolliNetSDK.initialize(config).getOrThrow()

// Bind BleService (foreground service for BLE scanning/advertising)
val intent = Intent(context, BleService::class.java)
context.bindService(intent, serviceConnection, Context.BIND_AUTO_CREATE)

// Periodic housekeeping
val tickJob = CoroutineScope(Dispatchers.IO).launch {
    while (isActive) {
        sdk.tick().onFailure { /* non-fatal */ }
        delay(1000)
    }
}
```

## Offline Transaction Workflow

### Phase 1: Prepare (requires internet)

**Flutter:**
```dart
final bundle = await PollinetSdk.prepareOfflineBundle(
  count: 5,
  senderKeypairBase64: walletKeypairBase64,
);
```

**Kotlin:**
```kotlin
val bundle = sdk.prepareOfflineBundle(
    count = 5,
    senderKeypair = walletKeypairBytes, // ByteArray (64 bytes)
).getOrThrow()
```

### Phase 2: Create & Sign (fully offline)

**Flutter:**
```dart
final nonce = await PollinetSdk.getAvailableNonce();

final unsignedTx = await PollinetSdk.createUnsignedOfflineTransaction(
  senderPubkey: walletAddress,
  nonceAuthorityPubkey: nonce!.authority,
  recipient: recipientAddress,
  amount: lamports,
  nonceData: nonce,
);

final signedTx = await signTransaction(unsignedTx);
```

**Kotlin:**
```kotlin
val nonce = sdk.getAvailableNonce().getOrThrow()

val unsignedTx = sdk.createUnsignedOfflineTransaction(
    senderPubkey = walletAddress,
    nonceAuthorityPubkey = nonce!!.authority,
    recipient = recipientAddress,
    amount = lamports,
    nonceData = nonce,
).getOrThrow()

val signedTx = signTransaction(unsignedTx)
```

### Phase 3: Queue for BLE Mesh (offline)

**Flutter:**
```dart
final txId = await PollinetSdk.acceptAndQueueExternalTransaction(
  base64SignedTx: signedTx,
);
```

**Kotlin:**
```kotlin
val txId = sdk.acceptAndQueueExternalTransaction(
    base64SignedTx = signedTx,
).getOrThrow()
```

### Phase 4: Relay & Submit (another device with internet)

Handled automatically by nearby devices running Pollinet. `BleService` receives fragments via GATT, `pushInbound()` feeds them to the reassembly engine, and when a transaction is fully reassembled it enters the received queue for RPC submission. `tick()` manages retry logic if submission fails. Confirmations relay back through the mesh.

## Transaction Types

| Type | Method | Use Case |
|------|--------|----------|
| SOL transfer | `createUnsignedTransaction()` | Send SOL |
| SPL token transfer | `createUnsignedSplTransaction()` | Send tokens (USDC, etc.) |
| Governance vote | `createUnsignedVote()` | DAO voting |
| Offline SOL | `createUnsignedOfflineTransaction()` | Offline SOL with nonce |
| Offline SPL | `createUnsignedOfflineSplTransaction()` | Offline token with nonce |

## MWA (Mobile Wallet Adapter) Signing Flow

For external wallet signing (Seed Vault, hardware wallets):

1. `createUnsignedOfflineTransaction()` → unsigned tx base64
2. `getRequiredSigners()` → list of pubkeys that must sign
3. `getTransactionMessageToSign()` → message bytes for MWA
4. Sign with MWA → signature bytes
5. `applySignature()` → attach signature to tx
6. `verifyAndSerialize()` → validate and serialize for submission

## Error Handling

**Flutter** — methods throw `PollinetException(code, message)`:
```dart
try {
  await PollinetSdk.initialize();
} on PollinetException catch (e) {
  print('${e.code}: ${e.message}');
}
```

**Kotlin** — methods return `Result<T>` wrapping `PolliNetException`:
```kotlin
sdk.initialize(config).onFailure { e ->
    if (e is PolliNetException) {
        Log.e("Pollinet", "${e.code}: ${e.message}")
    }
}
```

| Code | Meaning |
|------|---------|
| `INIT_ERROR` | SDK initialization failed |
| `NOT_INITIALIZED` | SDK method called before `initialize()` |
| `TX_ERROR` | Transaction creation/signing failed |
| `SIGNATURE_ERROR` | Signature application failed |
| `FRAGMENT_ERROR` | Transaction fragmentation failed |
| `QUEUE_ERROR` | Queue operation failed |
| `BUNDLE_ERROR` | Offline bundle preparation failed |

## Common Pitfalls

1. **Forgetting `tick()`**: Retries stall and timed-out fragments are never cleaned up without periodic tick calls
2. **No RPC URL**: Transaction creation requires an RPC endpoint in `SdkConfig`
3. **Wrong wallet for cached nonce**: Nonces are wallet-specific; switching wallets requires clearing and re-preparing
4. **Amounts in lamports**: 1 SOL = 1,000,000,000 lamports
5. **minSdk too low**: SDK requires API 29+ (Android 10)
6. **Missing battery optimization exemption**: BLE stops working in background without it
7. **(Kotlin only) Not binding BleService**: Unlike Flutter where the plugin handles this, Kotlin apps must bind `BleService` manually as a foreground service

## Monitoring & Debugging

**Flutter:**
```dart
final metrics = await PollinetSdk.metrics();
final outbound = await PollinetSdk.getOutboundQueueSize();
final received = await PollinetSdk.getReceivedQueueSize();
final debug = await PollinetSdk.debugOutboundQueue();
```

**Kotlin:**
```kotlin
val metrics = sdk.metrics().getOrThrow()
val outbound = sdk.getOutboundQueueSize().getOrThrow()
val received = sdk.getReceivedQueueSize().getOrThrow()
val debug = sdk.debugOutboundQueue().getOrThrow()
```

## Shutdown

**Flutter:**
```dart
tickTimer?.cancel();
await PollinetSdk.shutdown();
```

**Kotlin:**
```kotlin
tickJob.cancel()
sdk.shutdown()
context.unbindService(serviceConnection)
```

## Additional Resources

- For the complete API reference (both platforms), see [references/api-reference.md](references/api-reference.md)
- For architecture deep-dive (native SDK, Rust FFI, BLE service), see [references/architecture.md](references/architecture.md)
