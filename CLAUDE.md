# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is the **Cashfree Payment Gateway Flutter plugin SDK** (`flutter_cashfree_pg_sdk`, v2.8.1+57). It wraps native Android (Java) and iOS (Swift) Cashfree SDKs via Flutter method channels, exposing payment APIs to Flutter apps.

## Common Commands

```bash
# Install dependencies
flutter pub get

# Analyze/lint
flutter analyze

# Run tests
flutter test

# Run a single test file
flutter test test/flutter_cashfree_pg_sdk_test.dart

# Run the example app (from example/)
cd example && flutter run

# Example app dependencies
cd example && flutter pub get

# iOS: build for simulator (SPM by default on Flutter 3.44+; Flutter runs `pod install` itself
# for any plugins still on CocoaPods)
cd example && flutter build ios --simulator --debug

# Android: build (from android/)
cd android && ./gradlew build
```

## Architecture

### Plugin Structure
This is a Flutter federated plugin targeting Android, iOS, and Web:
- **Dart layer** (`lib/`): public API and method channel communication
- **Android layer** (`android/`): Java plugin (`FlutterCashfreePgSdkPlugin.java`)
- **iOS layer** (`ios/Classes/`): Swift plugin (`SwiftFlutterCashfreePgSdkPlugin.swift`) + Objective-C shim, distributed via both CocoaPods and Swift Package Manager
- **Example app** (`example/`): full integration demo

### Method Channel
All platform communication goes through a single channel named `'flutter_cashfree_pg_sdk'`.

Methods invoked from Dart to native:
- `doPayment` — Drop checkout
- `doWebPayment` — Web checkout
- `doUPIPayment` — UPI collect
- `doUPIPaymentWithUI` — UPI intent with UI
- `doNetbankingPayment` — Netbanking
- `doCardPayment` — Direct card
- `doSubscriptionPayment` — Subscription drop checkout (web)
- `doSubsUPIPayment` — Subscription UPI (element)
- `doSubsNetbankingPayment` — Subscription Netbanking/eNACH (element)
- `doSubsCardPayment` — Subscription Card (element)
- `response` — Poll for pending response from native (called on `setCallback`)

All native responses are serialized JSON strings with this shape:
```json
{ "status": "success|failed|exception", "data": { ... } }
```

### Key Design Patterns

**Singleton** — `CFPaymentGatewayService` is a singleton; entry point for all payments.

**Builder pattern** — All payment and session objects are constructed via builders with validation:
- `CFSessionBuilder` → `CFSession`
- `CFSubscriptionSessionBuilder` → `CFSubscriptionSession`
- `CFDropCheckoutPaymentBuilder`, `CFWebCheckoutPaymentBuilder`, `CFCardPaymentBuilder`, `CFUPIPaymentBuilder`, `CFNetbankingPaymentBuilder`, `CFSubscriptionPaymentBuilder`
- `CFSubsUPIBuilder` → `CFSubsUPI`, `CFSubsUPIPaymentBuilder` → `CFSubsUPIPayment`
- `CFSubsNetbankingBuilder` → `CFSubsNetbanking`, `CFSubsNetbankingPaymentBuilder` → `CFSubsNetbankingPayment`
- `CFSubsCardBuilder` → `CFSubsCard`, `CFSubsCardPaymentBuilder` → `CFSubsCardPayment`

**Usage flow:**
1. Build a `CFSession` (environment, orderId, paymentSessionId)
2. Build the payment object (e.g., `CFDropCheckoutPayment`)
3. Call `CFPaymentGatewayService().setCallback(onVerify, onError)` to register callbacks
4. Call `CFPaymentGatewayService().doPayment(cfPayment)`
5. Verify order server-side in `onVerify(orderId)`

### Subscription Element Payment Flow
Subscription element payments (UPI, Netbanking, Card) use `CFSubscriptionSession` instead of `CFSession`:
1. Build a `CFSubscriptionSession` (environment, subscriptionId, subscriptionSessionId)
2. Build the element object (e.g., `CFSubsNetbanking`) with required fields — builder validates all fields on `build()`
3. Build the payment object (e.g., `CFSubsNetbankingPayment`) wrapping session + element
4. Call `CFPaymentGatewayService().setCallback(onVerify, onError)` — response uses `responseSubscriptionMethod`
5. Call `CFPaymentGatewayService().doPayment(cfPayment)`

#### Subscription Netbanking fields
`channel` is fixed to `"link"` (not exposed). Required fields: `auth_mode`, `account_holder_name`, `account_number`, `account_type`, `account_bank_code`.
Auth mode options: `"net_banking"`, `"aadhaar"`, `"debit_card"`.

#### Subscription Card fields
`channel` is fixed to `"link"` (not exposed). Required fields: `card_number`, `card_holder_name`, `card_expiry_mm`, `card_expiry_yy`, `card_cvv`.

#### Subscription UPI fields
`channel` is fixed to `INTENT`. Required fields: `upi_id`.

### Subscription Element — Android Native Classes
Located in `com.cashfree.pg.core.api.subscription.*`:
- UPI: `CFSubsUpi` / `CFSubsUpiPayment` (package: `subscription.upi`)
- Netbanking/eNACH: `CFSubsNetBanking` / `CFSubsNetBankingPayment` (package: `subscription.enach`)
- Card: `CFSubsCard` / `CFSubsCardPayment` (package: `subscription.card`)

All subscription element payments call `gatewayService.doSubscriptionPayment()` with `CFSDKFlavour.SUBSCRIPTION`.

### Subscription Element — iOS Native Classes
Located in `CashfreePGCoreSDK` (requires `CashfreePG 2.3.2+`):
- UPI: `CFUPISubs` / `CFUPISubsPayment` — built via `CFUPISubsBuilder().setUPIID(id)` / `CFUPIPaymentSubsBuilder()`
- Netbanking/eNACH: `CFNetBankingSubs` / `CFNetbankingSubsPayment` — built via `CFNetbankingSubsBuilder().setAuthMode().setBankAccountCode().setAccountHolderName().setAccountNumber().setAccountType()` / `CFNetbankingSubsPaymentBuilder()`
- Card: `CFCardSubs` / `CFCardSubsPayment` — built via `CFCardSubsBuilder().setCardNumber().setCardHolderName().setCardExpiryMonth().setCardExpiryYear().setCVV()` / `CFCardPaymentSubsBuilder()`

All subscription element payments call `cfPaymentGatewayService.doSubsPayment(_:viewController:)`.

**iOS vs Android difference:** On iOS, `upi_id` is a URI scheme (e.g. `phonepe://`, `tez://`). On Android it is the PSP app package name (e.g. `com.phonepe.app`). The example app detects platform and sets the appropriate default/hint.

### Native SDK Versions
- Android: `com.cashfree.pg:api:2.8.1` (compileSdk 36, minSdk 19, targets Android 16). Needs AGP 8.9.1+ / Gradle 8.11.1+ and compileSdk 36+ in the host app (a build below either fails at `checkDebugAarMetadata`), because `core:2.8.0` depends on `androidx.browser:browser:1.10.0` (2.7.1 did not). Example app is on AGP 8.11.1 / Gradle 8.14.3.
- iOS: `CashfreePG 2.5.3` via CocoaPods / `cashfree/core-ios-sdk` tag `2.6.0` via SPM (iOS 13.0+ — the native frameworks are built with minos 13.0, Swift 5.0). CocoaPods trunk is read-only, so the podspec cannot move past 2.5.3; SPM is the only channel that gets new iOS SDK versions. SPM needs a plain `X.Y.Z` tag on `cashfree/core-ios-sdk` (cut on the merge commit of the `api-X.Y.Z` PR); the `api-`/`core-`/`ui-` tags are not valid SwiftPM versions.

### iOS Distribution — SPM + CocoaPods
The iOS plugin ships both a podspec (`ios/`, sources in `ios/Classes`) and a `Package.swift` (`ios/flutter_cashfree_pg_sdk/`). `Sources/flutter_cashfree_pg_sdk/SwiftFlutterCashfreePgSdkPlugin.swift` is a **symlink** into `ios/Classes` — edit the file in `ios/Classes`; pub resolves the symlink to a real file on publish. Flutter 3.44+ uses SPM by default.
- The SPM dependency is `https://github.com/cashfree/core-ios-sdk` (package identity `core-ios-sdk`). Its five binary targets declare no inter-dependencies, so `Package.swift` must list **all five** products (`CashfreePG`, `CashfreePGUISDK`, `CashfreePGCoreSDK`, `CashfreeAnalyticsSDK`, `CFNetworkSDK`) or the app crashes at launch with `Library not loaded`.
- The iOS `pluginClass` is `FlutterCashfreePgSdkPlugin`. Under CocoaPods it is the Objective-C shim in `ios/Classes`. SPM targets cannot mix Objective-C and Swift, so the SPM package instead has its own `FlutterCashfreePgSdkPlugin.swift` (not symlinked): a Swift subclass declared `@objc(FlutterCashfreePgSdkPlugin)`. Never add that subclass to `ios/Classes` — it would clash with the shim under CocoaPods.
- Adding a new Swift file to `ios/Classes/`? Also add a matching symlink in `ios/flutter_cashfree_pg_sdk/Sources/flutter_cashfree_pg_sdk/` (`ln -s ../../../Classes/<File>.swift`), or CocoaPods builds but SPM fails with missing symbols.
- Gotcha: building the example app with SPM fails with an identity mismatch (`flutter-cashfree-pg-sdk` vs `flutter_cashfree_pg_sdk`) if the repo is checked out in a folder not named `flutter_cashfree_pg_sdk`. Merchant apps are unaffected. Clone into the canonical name: `git clone git@github.com:cashfree/flutter-cashfree-pg-sdk.git flutter_cashfree_pg_sdk`. Also, Flutter caches package clones under `example/build/ios/SourcePackages` with `-skipPackageUpdates`; delete it if a newly published native tag "doesn't match".
- The example app cannot build iOS with SPM against a `git:` dependency on this plugin (e.g. `ref: <branch>`): Flutter adds an example-only override pointing at `../`, which clashes with the git copy's identity. Use `path: ../` for iOS in the example. A standalone merchant app with a `git:` dependency works fine.
- Testing the example via CocoaPods: set `enable-swift-package-manager: false` in `example/pubspec.yaml` **and** restore the pre-SPM Xcode project (`git checkout main -- example/ios/Runner.xcodeproj/project.pbxproj example/ios/Runner.xcodeproj/xcshareddata/xcschemes/Runner.xcscheme example/ios/Podfile.lock`), then `flutter clean`. The flag alone fails because the migrated project still references the SPM packages. Do not commit that state.

### Card Widget (special case)
`CFCardPayment` does not use a method channel. Instead, `CFCardWidget` is a Flutter widget rendered inline; card payment is completed directly from the widget's state via `CFCardWidgetState.completePayment()`. Card icon assets (Visa, Mastercard, etc.) are bundled in `assets/`.

### Web Support
`lib/flutter_cashfree_pg_sdk_web.dart` provides a stub/web implementation registered as `FlutterCashfreePgSdkWeb`.

## File Map — Subscription Element Payments

| File | Purpose |
|------|---------|
| `lib/api/cfpayment/subs/cfsubsupi.dart` | `CFSubsUPIBuilder` + `CFSubsUPI` model |
| `lib/api/cfpayment/subs/cfsubsupipayment.dart` | `CFSubsUPIPaymentBuilder` + `CFSubsUPIPayment` |
| `lib/api/cfpayment/subs/cfsubsnetbanking.dart` | `CFSubsNetbankingBuilder` + `CFSubsNetbanking` model |
| `lib/api/cfpayment/subs/cfsubsnetbankingpayment.dart` | `CFSubsNetbankingPaymentBuilder` + `CFSubsNetbankingPayment` |
| `lib/api/cfpayment/subs/cfsubscard.dart` | `CFSubsCardBuilder` + `CFSubsCard` model |
| `lib/api/cfpayment/subs/cfsubscardpayment.dart` | `CFSubsCardPaymentBuilder` + `CFSubsCardPayment` |

## Version Update Checklist
When bumping the SDK version, update:
1. `pubspec.yaml` — `version`
2. `ios/flutter_cashfree_pg_sdk.podspec` — `s.version` and `s.dependency "CashfreePG"`
2a. `ios/flutter_cashfree_pg_sdk/Package.swift` — `core-ios-sdk` `exact:` version (can be ahead of the podspec's CashfreePG version, since CocoaPods trunk is read-only)
3. `android/build.gradle` — Cashfree dependency version (`com.cashfree.pg:api:X.Y.Z`)
4. `ios/Classes/SwiftFlutterCashfreePgSdkPlugin.swift` — `versionNumber` constant
5. `android/src/main/java/com/cashfree/flutter_cashfree_pg_sdk/FlutterCashfreePgSdkPlugin.java` — `CF_FL_SDK_VERSION` constant
6. `CHANGELOG.md`
7. `CLAUDE.md` — version in Overview and Native SDK Versions

<!-- code-review-graph MCP tools -->
## MCP Tools: code-review-graph

**IMPORTANT: This project has a knowledge graph. ALWAYS use the
code-review-graph MCP tools BEFORE using Grep/Glob/Read to explore
the codebase.** The graph is faster, cheaper (fewer tokens), and gives
you structural context (callers, dependents, test coverage) that file
scanning cannot.

### When to use graph tools FIRST

- **Exploring code**: `semantic_search_nodes` or `query_graph` instead of Grep
- **Understanding impact**: `get_impact_radius` instead of manually tracing imports
- **Code review**: `detect_changes` + `get_review_context` instead of reading entire files
- **Finding relationships**: `query_graph` with callers_of/callees_of/imports_of/tests_for
- **Architecture questions**: `get_architecture_overview` + `list_communities`

Fall back to Grep/Glob/Read **only** when the graph doesn't cover what you need.

### Key Tools

| Tool | Use when |
| ------ | ---------- |
| `detect_changes` | Reviewing code changes — gives risk-scored analysis |
| `get_review_context` | Need source snippets for review — token-efficient |
| `get_impact_radius` | Understanding blast radius of a change |
| `get_affected_flows` | Finding which execution paths are impacted |
| `query_graph` | Tracing callers, callees, imports, tests, dependencies |
| `semantic_search_nodes` | Finding functions/classes by name or keyword |
| `get_architecture_overview` | Understanding high-level codebase structure |
| `refactor_tool` | Planning renames, finding dead code |

### Workflow

1. The graph auto-updates on file changes (via hooks).
2. Use `detect_changes` for code review.
3. Use `get_affected_flows` to understand impact.
4. Use `query_graph` pattern="tests_for" to check coverage.
