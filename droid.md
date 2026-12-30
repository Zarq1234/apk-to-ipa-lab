# Android-lite: AnvilMC

android.jar: /usr/local/lib/android/sdk/platforms/android-38.0-beta1/android.jar
assets: 563 files in the APK, 0 under names that start with a dot
own APK kept for native code: 107M
dex2jar: patched NewTransformer.java into dex-ir-2.4.39.jar
dex2jar: 2 dex files -> 18514 classes
ctorfix: 37 interface-method calls fixed in 22 classes
ctorfix: 1 super calls that named their own class pointed at the superclass
ctorfix: static initialiser taken out of 1 annotation types (0 reads of their fields redirected)
ctorfix: 1260 pass-through constructors added where R8 builds an object with an ancestor's constructor (the class's own constructor stays unrun)
ctorfix: 2 added constructors call Object() (their superclass is Object, which takes no arguments)
ctorfix: 2661 shared return tails copied onto their paths in 1354 methods
ctorfix: 0 methods with mixed-up value kinds repaired, 1704 with too small a max stack, 860 new arrays given a slot of their own
ctorfix: 1264 constructors put back in 1216 classes
java library: 34 newer members added to dalvik/system/VMRuntime, java/net/NetworkInterface, java/util/Locale, libcore/io/BlockGuardOs, sun/misc/Unsafe
MobiVM boxing fix: ios/arm64/librobovm-core.a: 6 instructions changed (numbers near Integer.MAX_VALUE box without a crash)
MobiVM boxing fix: ios/arm64-simulator/librobovm-core.a: 6 instructions changed (numbers near Integer.MAX_VALUE box without a crash)
MobiVM boxing fix: ios/x86_64-simulator/librobovm-core.a: 2 instructions changed
MobiVM argument fix: ios/arm64/librobovm-core.a: 30 instructions changed (booleans, bytes, chars and shorts take their own size on the stack)
MobiVM argument fix: ios/arm64-simulator/librobovm-core.a: 30 instructions changed (booleans, bytes, chars and shorts take their own size on the stack)
ads: the app uses Google's ads, shrunk (R8) so most of its classes were renamed: its ads go through Google's own engine calls, answered with Google's iPhone ads kit
ads: no iPhone ad codes were given (the converter's ads setting), so Google's test ads show; they earn nothing. Add the iPhone app's codes from AdMob: app=ca-app-pub-...~... banner=ca-app-pub-.../... (see TUTORIAL.md)
ads: the Android app's AdMob code is ca-app-pub-1863992921229342~7329382212 (not used on iPhone)
ads: the app asks for consent itself (Google's consent kit, renamed): its own message runs, and its answer goes to the iPhone kit
app classes: 18680 (dropped 8 that the runtime provides)
ads: 54 classes of Google's Android ads engine left out (never run with the iPhone kit); 5699 kept for the app's own ad code
native methods given Java bodies: 0; library loads routed: 11; native methods with no stand-in: 257
compat: 45 missing methods rewritten, 7 without helper, 2 classes absent from the rt
java resources: 351 files from the APK added to app.jar
coverage: 99.6% (92359 of 92690 framework uses), 63 missing classes, 88 missing members
## Not covered yet: Android classes in the app's code (uses; some may sit on paths it never takes)
- android.opengl.GLException (19)
- android.media.metrics.TrackChangeEvent$Builder (17)
- android.media.AudioRecordingConfiguration (16)
- android.app.ApplicationExitInfo (15)
- android.media.metrics.PlaybackMetrics$Builder (14)
- android.app.Notification$ProgressStyle (8)
- android.media.metrics.PlaybackErrorEvent$Builder (6)
- android.media.metrics.PlaybackSession (6)
- android.text.Annotation (6)
- android.adservices.measurement.MeasurementManager (4)
- android.adservices.topics.GetTopicsRequest$Builder (4)
- android.credentials.CreateCredentialRequest$Builder (4)
- android.credentials.CredentialOption$Builder (4)
- android.graphics.drawable.AnimatedImageDrawable (4)
- android.media.LoudnessCodecController (4)
- android.media.metrics.NetworkEvent$Builder (4)
- android.media.metrics.PlaybackStateEvent$Builder (4)
- android.media.projection.MediaProjection (4)
- android.renderscript.ScriptIntrinsicBlur (4)
- android.adservices.topics.EncryptedTopic (3)
- android.adservices.topics.Topic (3)
- android.app.BroadcastOptions (3)

## Google Play services on iPhone

Google's own server checks (sign-in tokens, Play Integrity, purchase signatures) are never faked: they fail, and the developer checks with Apple instead.

| Feature | On iPhone | Developer setup |
|---|---|---|
| Fused location | works: Core Location | nothing (the location prompt sentence is added) |
| Google Sign-In | works as Sign in with Apple: the account's ID token is Apple's | Sign in with Apple capability; your server checks the token with Apple (audience = bundle id), not Google |
| One Tap / Identity sign-in | not mapped: fails cleanly | use the Google Sign-In client, which becomes Sign in with Apple |
| Credential Manager | not mapped: fails cleanly | passwords and passkeys need iPhone's own APIs |
| Firebase Cloud Messaging | works on APNs: the token the app gets is the APNs device token | an APNs key in your Apple developer account, the aps-environment entitlement, and your server sending through APNs |
| Firebase Auth | email and password work over the network; Google sign-in gives Apple's token | turn on the Apple provider in Firebase Auth for accounts made with Sign in with Apple |
| Play Billing | works on StoreKit: same product ids, App Store prices and payment sheet | the products in App Store Connect with the same ids; your server checks purchases with Apple (no Google signature) |
| Play Integrity | not available: the call fails (no faking Google's verdict) | App Attest on iPhone, checked by your server |
| Google Mobile Ads | not swapped: the app was shrunk (R8) and most of Google's ads classes were renamed, so its ads don't show | convert a build that keeps them: -keep class com.google.android.gms.ads.** { *; } in the app's ProGuard rules |
| Nearby | not available | Multipeer Connectivity |

### Entitlements to turn on when signing

The IPA is unsigned. In your Apple developer account turn these capabilities on for the bundle id, and sign with this entitlements file:

- `aps-environment`: push (APNs); use development for Xcode test builds
- `com.apple.developer.applesignin`: Sign in with Apple
- `com.apple.developer.associated-domains`: web links open the app (Universal Links): each site also serves /.well-known/apple-app-site-association naming the app

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>aps-environment</key><string>production</string>
  <key>com.apple.developer.applesignin</key><array><string>Default</string></array>
  <key>com.apple.developer.associated-domains</key><array><string>applinks:anvil-mc.com</string></array>
</dict></plist>
```

## Android key store

The app keeps keys in Android's key store. On iPhone they are kept in the app's private files, not in the Secure Enclave, and fingerprint or lock-screen limits on a key are not enforced.
verify: stack sizes recomputed in 6 classes
stack sizes recomputed in 6 classes; verify: 0 of 89004 app methods have code the JVM cannot map
lx: translated and assembled on Linux (142M for both iPhone and Simulator)
autostub: 108 classes generated (120 overrides inherited from the runtime), 97 members added, 0 filled in
JDK classes used at run time that the iPhone runtime lacks: 2 (javax.naming.directory.InitialDirContext, java.util.concurrent.atomic.LongAdder)

## Linux test run (headless Android-lite)
exit 0
SUMMARY: PASS

## Steps
- `wait 3000` -> ok
- `shot 01-launch` -> saved 01-launch.png
- `dump 01-launch` -> saved 01-launch.tree.txt
- `wait 3000` -> ok
- `shot 02-later` -> saved 02-later.png

## Missing Android features hit
- android.content.Context.bindService()
- bindService com.google.android.play.core.install.BIND_UPDATE_SERVICE com.android.vending
- BitmapShader
- ImageView.setImageIcon

## Smoothness
- idle layouts: 1 in 1 s (80 views measured)
- idle main thread: longest task 2 ms, 0 over 16 ms
- full relayout: 2.4 ms, 482 views measured
- one-view relayout: 1.22 ms, 81 views measured

## Notes (system actions)
- StoreKit observer added
- ads start (test devices , child -1, under age -1, rating , consent false, tracking prompt false)
- push: asked for notifications (allowed), APNs token issued
- StoreKit products asked [supporter_subscription]
- StoreKit restore

## Log (last 200 lines)
```
droid: start com.armmc.app density 3.0 screen 1170x2289
droid: provider com.google.android.gms.ads.MobileAdsInitProvider not created: java.lang.ClassNotFoundException: com.google.android.gms.ads.MobileAdsInitProvider
D/FirebaseSessions: Dependency to CRASHLYTICS added.
I/FirebaseApp: Device unlocked: initializing all Firebase APIs for app [DEFAULT]
W/FirebaseMessaging: Failed to resolve IID implementation package, falling back
W/FirebaseMessaging: Failed to find package android.content.pm.PackageManager$NameNotFoundException: com.google.android.gms
W/Metadata: Failed to find package android.content.pm.PackageManager$NameNotFoundException: com.google.android.gms
W/GooglePlayServicesUtil: com.armmc.app requires the Google Play Store, but it is missing.
E/DynamiteModule: Invalid GmsCore APK, remote loading disabled.
I/DynamiteModule: Considering local module com.google.android.gms.measurement.dynamite:155 and remote module com.google.android.gms.measurement.dynamite:0
I/DynamiteModule: Selected local version of com.google.android.gms.measurement.dynamite
E/DynamiteModule: Invalid GmsCore APK, remote loading disabled.
I/FA: App measurement disabled via the manifest
I/FA: App measurement initialized, version: 133005
I/FA: To enable debug logging run: adb shell setprop log.tag.FA VERBOSE
I/FA: To enable faster debug mode event logging run:
  adb shell setprop debug.firebase.analytics.app com.armmc.app
D/FirebaseSessions: Initializing Firebase Sessions 3.0.3.
I/FirebaseCrashlytics: Initializing Firebase Crashlytics 20.0.3 for com.armmc.app
D/FirebaseSessions: Subscriber CRASHLYTICS registered.
D/FirebaseSessions: Notified CRASHLYTICS of new session 521bb6a311cf4797b3334b092697459e
W/GooglePlayServicesUtil: com.armmc.app requires the Google Play Store, but it is missing.
W/FA: Service invalid
I/FirebaseInitProvider: FirebaseApp initialization successful
D/WM-WrkMgrInitializer: Initializing WorkManager with default configuration.
I/FirebaseCrashlytics: Saved version control info
D/WM-PackageManagerHelper: androidx.work.impl.background.systemjob.SystemJobService enabled
D/WM-Schedulers: Created SystemJobScheduler and enabled SystemJobService
D/WM-ForceStopRunnable: The default process name was not specified.
D/WM-ForceStopRunnable: Performing cleanup operations.

## Not covered yet: Android parts the app called while running (calls)
- bindService com.google.android.play.core.install.BIND_UPDATE_SERVICE com.android.vending (1)
- android.content.Context.bindService() (1)
- ImageView.setImageIcon (1)
- BitmapShader (1)
missing parts: 4 Android parts called but not translated; 13 native libraries; 99.6% of Android uses covered
