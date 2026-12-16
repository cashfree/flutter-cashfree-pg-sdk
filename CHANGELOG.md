## 2.8.1+57

* Upgrade android sdk version v2.8.1
* iOS sdk version unchanged (v2.6.0 via Swift Package Manager, v2.5.3 via CocoaPods)

## 2.8.0+56

* Upgrade android sdk version v2.8.0
* Android: the native SDK now depends on `androidx.browser:browser:1.10.0` (Chrome Custom Tabs), which requires Android Gradle Plugin 8.9.1 or higher (and so Gradle 8.11.1 or higher) and `compileSdk` 36 or higher. Apps below either fail at `checkDebugAarMetadata`; upgrade AGP and `compileSdk` before updating this plugin.
* Upgrade iOS sdk version v2.6.0 for Swift Package Manager builds (the default on Flutter 3.44+)
* CocoaPods builds stay on iOS sdk v2.5.3, because CocoaPods trunk is read-only and CashfreePG 2.6.0 cannot be published there. iOS sdk v2.6.0 is available through Swift Package Manager only.

## 2.7.0+55

* Upgrade android sdk version v2.7.1
* iOS sdk version unchanged (v2.5.3)

## 2.6.0+54

* Swift Package Manager support for iOS. The plugin now ships `ios/flutter_cashfree_pg_sdk/Package.swift` alongside the podspec, so apps build with either of Flutter's iOS dependency managers. CocoaPods integration is unchanged.
* Minimum iOS version is now 13.0, matching the native Cashfree iOS SDK (its frameworks already required iOS 13.0).
* Upgrading an existing app: run `flutter clean` once after updating, so the old CocoaPods build of the plugin isn't left behind in the app bundle.

## 2.5.0+53

* Upgrade android sdk version v2.6.1
* Upgrade ios sdk version v2.5.3

## 2.4.0+52

* Upgrade ios sdk version v2.4.0 
* Upgrade android sdk version v2.4.0
* Android 16 migration
* FlutterImplicitEngineDelegate support

## 2.3.4+51

* ios NB Back button enable
* FlutterImplicitEngineDelegate support


## 2.3.3+50

* Flutter 3.38.0 support
* FlutterImplicitEngineDelegate support

## 2.3.2+49

* Upgrade android sdk version 2.3.2
* Upgrade ios sdk version 2.3.2
* Support for new iOS PSP apps
* Subscription Element API Support


## 2.2.10+48

* Upgrade android sdk version 2.2.9
* Upgrade ios sdk version 2.2.7
* Support for new iOS PSP apps

## 2.2.9+47

* Android SDK compatibility with API level 35

## 2.2.8+46

* Introduced iOS Subscription Checkout flow
* Upgrade android sdk version 2.2.4

## 2.2.7+45

* Introduced Android Subscription Checkout flow

## 2.2.6+44

* Upgrade android sdk version 2.2.2
* iOS version updated to 2.2.1

## 2.2.5+43

* Added Payfast in iOS and Android.

## 2.2.4+42

* Upgrade android sdk version
* iOS version updated to 2.1.0

## 2.2.3+41

* Deprecated Drop Checkout Payment.

## 2.2.2+40

* Introduced Auto OTP read in Android

## 2.2.1+39

* Cashfree Android SDK updated to latest version.
* Google Play Integrity Library updated.

## 2.2.0+38

* Added UPI only payment flow with the UI powered by Cashfree Payments.

## 2.1.7+37

* Updated iOS sdk to 2.0.18

## 2.1.6+36

* OTP Auto Read functionality for card component in android.

## 2.1.5+35

* OTP Auto Read functionality for card component in android.

## 2.1.4+34

* OTP Auto Read functionality for card component in android.

## 2.1.3+33

* Android status bar theme bug fix.
* NPCI logo changes in Android recon view

## 2.1.2+32

* Bug Fixes in Android.

## 2.1.1+31

* Addressed namespace build issue with Android CompileSdk 34.

## 2.1.0+30

* Android SDK updated to 2.1.6

## 2.0.26+29

* Now the SDK supports making payments with saved cards.

## 2.0.25+28

* Screen restart issue handle in Android SDK.

## 2.0.24+27

* Changed the card listener response.

## 2.0.23+26

* Added multiple card icons.

## 2.0.22+25

* Added Rupay card icon.

## 2.0.21+24

* Card Component GetTDR Bug Fix

## 2.0.20+23

* Netbanking Element component in flutter
* Save Card in Card Component

## 2.0.19+22

* Added TDR and Card Bin Functionality for Card.

## 2.0.18+21

* Upgraded android compile sdk version to 34
* Key matching for android and ios in get installed upi apps

## 2.0.17+20

* Upgraded android compile sdk version to 34
* Key matching for android and ios in get installed upi apps

## 2.0.16+19

* Added CFTheme in web checkout for android

## 2.0.15+18

* Added card widget. Now non PCI DSS compliant merchants can use the SDK to integrate card payments.
* Added seamless upi intent and collect. Now merchants can build their own ui and make payments using the SDK for upi.

## 2.0.14+17

* Bug Fix in android for auto read OTP.

## 2.0.13+16

* A new version of android sdk has been added.
* Now android users can make payment by tapping their card on the phone with the NFC feature.

## 2.0.10+13

* Android Bug fix where Netbanking was shown when UPI was sent as payment component.

## 2.0.9+12

* Added Redirect Flow in Flutter Web
* Flutter web drop js fix

## 2.0.8+11

* Added webcheckout flow in Android and iOS
* Flutter web bug fix

## 2.0.7+10

* Multiple result call fix in Android.

## 2.0.6+9

* Android component builder bug fix.

## 2.0.5+8

* Fixed iOS crash issue in recon.
* Fixed iOS native OTP issue for cards.

## 2.0.4+7

* Fixed dependency missing issue in Android SDK version.

## 2.0.3+6

* Android integrity bug fix.
* Flutter Web blank screen bug fix.

## 2.0.2+5

* Android UPI Intent pay button issue fix

## 2.0.1+4

* iOS podspec file error fix.

## 2.0.0+3

* Support for payment_session_id
* Refer [Android](https://docs.cashfree.com/docs/android-changelog) and [iOS](https://docs.cashfree.com/docs/ios-changelog)

## 0.0.2+2

* Android Bu Fixes


## 0.0.1+1

* This is the initial release of the new integration provided by Cashfree Payments.
