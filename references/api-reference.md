# Pollinet SDK API Reference

API reference for both the **Flutter plugin** (`pollinet_flutter`) and the **Kotlin/Android native SDK** (`pollinet-android`).

## Platform Conventions

| | Flutter | Kotlin |
|---|---|---|
| Import | `import 'package:pollinet_flutter/pollinet_sdk.dart';` | `import xyz.pollinet.sdk.*` |
| Class | `PollinetSdk` (static methods) | `PolliNetSDK` (instance via `initialize()`) |
| Async | `Future<T>` | `suspend fun` → `Result<T>` |
| Errors | Throws `PollinetException` | `Result.failure(PolliNetException)` |
| Amounts | `int` (Dart) | `Long` (Kotlin) |

Below, each method shows **Flutter** signature first, then **Kotlin**.

---

## Table of Contents

1. [Core Lifecycle](#core-lifecycle)
2. [Permission Management](#permission-management)
3. [Transaction Builders](#transaction-builders)
4. [Signature Helpers](#signature-helpers)
5. [Offline Bundle Management](#offline-bundle-management)
6. [MWA Support](#mwa-support)
7. [BLE Transport](#ble-transport)
8. [Fragmentation](#fragmentation)
9. [Queue Management](#queue-management)
10. [Autonomous Relay](#autonomous-relay)
11. [Queue Persistence](#queue-persistence)
12. [Data Types](#data-types)

---

## Core Lifecycle

### `initialize`

**Flutter:** `static Future<bool> initialize({SdkConfig? config})`
**Kotlin:** `suspend fun initialize(config: SdkConfig): Result<PolliNetSDK>` (companion object)

Initialize the SDK. Must be called before any other method. Kotlin returns the SDK instance; Flutter uses static methods after init.

### `shutdown`

**Flutter:** `static Future<bool> shutdown()`
**Kotlin:** `fun shutdown()` (no return value)

Release all SDK resources. Cancel tick timer and unbind BleService before calling.

### `version`

**Flutter:** `static Future<String> version()`
**Kotlin:** `fun version(): String` (companion object, synchronous)

---

## Permission Management

These methods are available on the **Flutter plugin only** (via `PollinetPlugin.kt`). For Kotlin native, handle BLE permissions directly using Android's `ActivityCompat` / `ContextCompat`.

### `checkPermissions()`
**Flutter only.** Returns `Future<Map<String, String>>` — permission name → `"granted"` or `"denied"`

### `requestPermissions()`
**Flutter only.** Returns `Future<Map<String, String>>` — status after request

### `checkBatteryOptimization()`
**Flutter only.** Returns `Future<bool>` — `true` if exempted

### `requestBatteryOptimization()`
**Flutter only.** Returns `Future<bool>` — `true` if request initiated

**Kotlin equivalent:** Use `PowerManager.isIgnoringBatteryOptimizations()` and `Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` directly.

---

## Transaction Builders

### `createUnsignedTransaction`

Create an unsigned SOL transfer transaction.

**Flutter:**
```dart
Future<String> createUnsignedTransaction({
  required String sender,
  required String recipient,
  required String feePayer,
  required int amount,
  String? nonceAccount,
  CachedNonceData? nonceData,
})
```

**Kotlin:**
```kotlin
suspend fun createUnsignedTransaction(
    sender: String,
    recipient: String,
    feePayer: String,
    amount: Long,
    nonceAccount: String? = null,
    nonceData: CachedNonceData? = null,
): Result<String>
```

Returns unsigned transaction as base64 string.

### `createUnsignedSplTransaction`

Create an unsigned SPL token transfer.

**Parameters:** `senderWallet`, `recipientWallet`, `feePayer`, `mintAddress`, `amount`, optional `nonceAccount`/`nonceData`

**Flutter:** `Future<String>` | **Kotlin:** `Result<String>`

### `createUnsignedVote`

Create an unsigned governance vote transaction.

**Parameters:** `voter`, `proposalId`, `voteAccount`, `choice`, `feePayer`, optional `nonceAccount`/`nonceData`

**Flutter:** `Future<String>` | **Kotlin:** `Result<String>`

---

## Signature Helpers

### `prepareSignPayload`

Extract message bytes that need to be signed from a transaction.

**Flutter:** `Future<String?> prepareSignPayload(String base64Tx)`
**Kotlin:** `suspend fun prepareSignPayload(base64Tx: String): ByteArray?`

Note: Flutter returns base64 string; Kotlin returns raw bytes.

### `applySignature`

Apply a signature to a transaction.

**Flutter:**
```dart
Future<String> applySignature({
  required String base64Tx,
  required String signerPubkey,
  required String signatureBytesBase64,
})
```

**Kotlin:**
```kotlin
suspend fun applySignature(
    base64Tx: String,
    signerPubkey: String,
    signatureBytes: ByteArray,
): Result<String>
```

Note: Flutter takes signature as base64 string; Kotlin takes raw `ByteArray`.

### `verifyAndSerialize`

Verify all signatures and serialize for submission or fragmentation.

**Flutter:** `Future<String> verifyAndSerialize(String base64Tx)`
**Kotlin:** `suspend fun verifyAndSerialize(base64Tx: String): Result<String>`

---

## Offline Bundle Management

### `prepareOfflineBundle`

Create nonce accounts on-chain and cache locally. **Requires internet.**

**Flutter:**
```dart
Future<OfflineTransactionBundle> prepareOfflineBundle({
  required int count,
  required String senderKeypairBase64,
  String? bundleFile,
})
```

**Kotlin:**
```kotlin
suspend fun prepareOfflineBundle(
    count: Int,
    senderKeypair: ByteArray,    // 64-byte keypair
    bundleFile: String? = null,
): Result<OfflineTransactionBundle>
```

Note: Flutter takes keypair as base64 string; Kotlin takes raw `ByteArray`.

### `createOfflineTransaction`

Create a fully offline transaction using cached nonce and keypairs.

**Flutter:** `Future<String>` — params: `senderKeypairBase64`, `nonceAuthorityKeypairBase64`, `recipient`, `amount`
**Kotlin:** `suspend fun createOfflineTransaction(senderKeypair: ByteArray, nonceAuthorityKeypair: ByteArray, recipient: String, amount: Long): Result<String>`

### `submitOfflineTransaction`

Submit an offline-created transaction to the blockchain. **Requires internet.**

**Flutter:** `Future<String> submitOfflineTransaction({required String transactionBase64, bool verifyNonce = true})`
**Kotlin:** `suspend fun submitOfflineTransaction(transactionBase64: String, verifyNonce: Boolean = true, onSuccess: ((String) -> Unit)? = null): Result<String>`

Kotlin variant includes an optional `onSuccess` callback invoked with the transaction signature.

### `getAvailableNonce`

Get the next unused cached nonce account.

**Flutter:** `Future<CachedNonceData?>` | **Kotlin:** `Result<CachedNonceData?>`

### `refreshOfflineBundle`

Refresh all cached nonce data from on-chain. **Requires internet.**

**Flutter:** `Future<int>` | **Kotlin:** `Result<Int>` — number of nonces refreshed

### `cacheNonceAccounts`

Cache nonce data from existing on-chain nonce accounts.

**Flutter:** `Future<int> cacheNonceAccounts(List<String> nonceAccounts)`
**Kotlin:** `suspend fun cacheNonceAccounts(nonceAccounts: List<String>): Result<Int>`

---

## MWA Support

Methods for Mobile Wallet Adapter / external wallet signing flows.

### `createUnsignedOfflineTransaction`

Create unsigned offline transaction for external signing. Takes public keys only.

**Flutter:** params `senderPubkey`, `nonceAuthorityPubkey`, `recipient`, `amount`, optional `nonceData` → `Future<String>`
**Kotlin:** same params → `Result<String>`

### `createUnsignedOfflineSplTransaction`

Create unsigned offline SPL token transfer.

**Flutter/Kotlin:** params `senderWallet`, `recipientWallet`, `mintAddress`, `amount`, `feePayer`, optional `nonceData` → `String` (base64)

### `getRequiredSigners`

**Flutter:** `Future<List<String>>` | **Kotlin:** `Result<List<String>>`

### `getTransactionMessageToSign`

**Flutter:** `Future<String>` | **Kotlin:** `Result<String>` — message bytes (base64)

### `createUnsignedNonceTransactions`

Create unsigned nonce account creation transactions for MWA signing.

**Flutter:** `Future<List<UnsignedNonceTransaction>>` — params: `count`, `payerPubkey`
**Kotlin:** `Result<List<UnsignedNonceTransaction>>` — same params

### `addNonceSignature`

Add nonce keypair signature to a payer-signed transaction.

**Flutter/Kotlin:** params `payerSignedTransactionBase64`, `nonceKeypairBase64: List<String>` → `String`

### `refreshBlockhashInUnsignedTransaction`

Refresh the blockhash in an unsigned transaction (use before MWA signing to prevent expiry).

**Flutter:** `Future<String>` | **Kotlin:** `Result<String>`

### Kotlin-only convenience methods

These are only available on the Kotlin native SDK:

- **`createUnsignedNonceAccountsAndCache(count, payerPubkey, onCreated?)`** — creates unsigned nonce txs with optional callback
- **`submitNonceAccountCreationAndCache(unsignedTransaction, finalSignedTransactionBase64)`** — submits and auto-caches nonce accounts
- **`cacheNonceAccountsAfterSubmission(transactions, successfulSignatures)`** — batch cache after successful submission

---

## BLE Transport

### `pushInbound`

Push data received from BLE GATT characteristic into the reassembly engine.

**Flutter:** `Future<bool> pushInbound(String dataBase64)`
**Kotlin:** `suspend fun pushInbound(data: ByteArray): Result<Unit>`

Note: Flutter takes base64 string; Kotlin takes raw `ByteArray`.

### `nextOutbound`

Get the next outbound frame to send over BLE.

**Flutter:** `Future<String?> nextOutbound({int maxLen = 1024})` — returns base64 or null
**Kotlin:** `suspend fun nextOutbound(maxLen: Int = 1024): ByteArray?` — returns raw bytes or null

### `tick`

Periodic housekeeping: handles retry scheduling, timeout expiration, and flushes ready outbound frames. Does **not** drive BLE I/O or fragment reassembly (those happen via `BleService` + `pushInbound`/`nextOutbound`). Must be called periodically (1-8 seconds).

**Flutter:** `Future<List<String>> tick()`
**Kotlin:** `suspend fun tick(): Result<List<String>>`

### `metrics`

Get transport metrics snapshot.

**Flutter:** `Future<MetricsSnapshot>` | **Kotlin:** `Result<MetricsSnapshot>`

### `clearTransaction`

Clear a transaction from all buffers.

**Flutter:** `Future<bool> clearTransaction(String txId)`
**Kotlin:** `suspend fun clearTransaction(txId: String): Result<Unit>`

---

## Fragmentation

### `fragment`

Fragment a transaction for BLE transmission.

**Flutter:** `Future<FragmentList> fragment({required String txBytesBase64, int? maxPayload})`
**Kotlin:** `suspend fun fragment(txBytes: ByteArray, maxPayload: Int? = null): Result<FragmentList>`

### `fragmentTransaction`

Fragment a signed transaction into `FragmentData` objects.

**Flutter:** `Future<List<FragmentData>>` | **Kotlin:** `Result<List<FragmentData>>`

### `reconstructTransaction`

Reconstruct a transaction from BLE fragments.

**Flutter:** `Future<String>` | **Kotlin:** `Result<String>` — base64

### `getFragmentationStats`

Get fragmentation statistics (size, count, efficiency).

**Flutter:** `Future<FragmentationStats>` | **Kotlin:** `Result<FragmentationStats>`

### `prepareBroadcast`

Prepare a transaction for BLE mesh broadcast (fragment + wrap in mesh packets).

**Flutter:** `Future<BroadcastPreparation>` | **Kotlin:** `Result<BroadcastPreparation>`

---

## Queue Management

### `acceptAndQueueExternalTransaction`

Accept a pre-signed transaction, fragment it, and queue for BLE broadcast. Primary high-level method for sending transactions.

**Flutter:** `Future<String> acceptAndQueueExternalTransaction({required String base64SignedTx, int? maxPayload})`
**Kotlin:** `suspend fun acceptAndQueueExternalTransaction(base64SignedTx: String, maxPayload: Int? = null): Result<String>`

Returns transaction ID.

### `pushOutboundTransaction`

Push transaction to outbound queue with priority.

**Flutter:** params `txBytesBase64`, `txId`, `fragments`, `priority` → `Future<bool>`
**Kotlin:** params `txBytes: ByteArray`, `txId`, `fragments`, `priority` → `Result<Unit>`

### `popOutboundTransaction`

**Flutter:** `Future<OutboundTransaction?>` | **Kotlin:** `Result<OutboundTransaction?>`

### `getOutboundQueueSize`

**Flutter:** `Future<int>` | **Kotlin:** `Result<Int>`

### `addToRetryQueue`

**Flutter:** params `txBytesBase64`, `txId`, `error` → `Future<bool>`
**Kotlin:** params `txBytes: ByteArray`, `txId`, `error` → `Result<Unit>`

### `popReadyRetry`

**Flutter:** `Future<RetryItem?>` | **Kotlin:** `Result<RetryItem?>`

### `getRetryQueueSize`

**Flutter:** `Future<int>` | **Kotlin:** `Result<Int>`

### `queueConfirmation`

**Flutter/Kotlin:** params `txId`, `signature` → success

### `popConfirmation`

**Flutter:** `Future<Confirmation?>` | **Kotlin:** `Result<Confirmation?>`

### `getConfirmationQueueSize`

**Flutter:** `Future<int>` | **Kotlin:** `Result<Int>`

### `getQueueMetrics`

**Flutter:** `Future<QueueMetrics>` | **Kotlin:** `Result<QueueMetrics>`

---

## Autonomous Relay

### `pushReceivedTransaction`

Push a reassembled transaction into the auto-submission queue.

**Flutter:** `Future<PushResponse>` (takes base64 string)
**Kotlin:** `Result<PushResponse>` (takes `ByteArray`)

### `nextReceivedTransaction`

**Flutter:** `Future<ReceivedTransaction?>` | **Kotlin:** `Result<ReceivedTransaction?>`

### `getReceivedQueueSize`

**Flutter:** `Future<int>` | **Kotlin:** `Result<Int>`

### `getFragmentReassemblyInfo`

**Flutter:** `Future<FragmentReassemblyInfoList>` | **Kotlin:** `Result<FragmentReassemblyInfoList>`

### `markTransactionSubmitted`

**Flutter:** `Future<bool>` (base64 string) | **Kotlin:** `Result<Boolean>` (`ByteArray`)

### `cleanupOldSubmissions`

**Flutter:** `Future<bool>` | **Kotlin:** `Result<Boolean>`

### `relayConfirmation`

**Flutter:** `Future<bool>` | **Kotlin:** `Result<Unit>`

---

## Queue Persistence

### `saveQueues` / `autoSaveQueues` / `clearAllQueues`

**Flutter:** `Future<bool>` | **Kotlin:** `Result<Unit>`

### `cleanupStaleFragments`

**Flutter:** `Future<int>` | **Kotlin:** `Result<Int>` — number cleaned

### `cleanupExpired`

**Flutter:** `Future<CleanupExpiredResponse>`
**Kotlin:** `Result<Pair<Int, Int>>` — (confirmations cleaned, retries cleaned)

### `debugOutboundQueue`

**Flutter:** `Future<OutboundQueueDebug>` | **Kotlin:** `Result<OutboundQueueDebug>`

---

## Data Types

Data types are structurally identical across platforms. Dart uses `toMap()`/`fromMap()` serialization; Kotlin uses `@Serializable` (kotlinx.serialization).

### `SdkConfig`

| Field | Dart type | Kotlin type | Default | Description |
|-------|-----------|-------------|---------|-------------|
| `version` | `int` | `Int` | `1` | Config version |
| `rpcUrl` | `String?` | `String?` | `null` | Solana RPC URL (required for tx creation) |
| `enableLogging` | `bool` | `Boolean` | `true` | Enable SDK logging |
| `logLevel` | `String?` | `String?` | `null` | `'debug'`, `'info'`, `'warn'`, `'error'` |
| `storageDirectory` | `String?` | `String?` | `null` | Custom storage path |

### `CachedNonceData`

Fields: `nonceAccount`, `authority`, `blockhash`, `lamportsPerSignature`, `cachedAt`, `used`

### `OfflineTransactionBundle`

Fields: `nonceCaches` (list), `maxTransactions`, `createdAt`
Computed: `availableNonces`, `usedNonces`, `totalNonces` (Dart: getters, Kotlin: functions)

### `MetricsSnapshot`

Fields: `fragmentsBuffered`, `transactionsComplete`, `reassemblyFailures`, `lastError`, `updatedAt`

### `Priority`

Flutter: `Priority.high`, `Priority.normal`, `Priority.low`
Kotlin: `Priority.HIGH`, `Priority.NORMAL`, `Priority.LOW`

### Other types

- **`OutboundTransaction`** — `txId`, `originalBytes`, `fragmentCount`, `priority`, `createdAt`, `retryCount`
- **`RetryItem`** — `txBytes`, `txId`, `attemptCount`, `lastError`, `nextRetryInSecs`, `ageSeconds`
- **`Confirmation`** — `txId`, `status` (Kotlin: sealed class `ConfirmationStatus.Success`/`.Failed`; Flutter: `statusType` enum + nullable `signature`/`error`)
- **`QueueMetrics`** — `outboundSize`, `outbound{High,Normal,Low}Priority`, `confirmationSize`, `retrySize`, `retryAvgAttempts`
- **`FragmentationStats`** — `originalSize`, `fragmentCount`, `maxFragmentSize`, `avgFragmentSize`, `totalOverhead`, `efficiency`
- **`FragmentData`** — `transactionId`, `fragmentIndex`, `totalFragments`, `dataBase64`

### Exception types

- **Flutter:** `PollinetException` with `code` and `message` fields
- **Kotlin:** `PolliNetException` extends `Exception`, with `code` property and formatted message `"[$code] $message"`
