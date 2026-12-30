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
droid-gms: Play services stand-in ready (location, push, sign-in, billing on Apple's services)
droid-gms: client-side Play services check answered by the stand-in (GoogleApiAvailability reports SUCCESS)
E/ArmMCApplication: Failed to preload libfrp.so — tunnel unavailable until restart
java.lang.UnsatisfiedLinkError: no frp in java.library.path: /usr/java/packages/lib:/usr/lib64:/lib64:/lib:/usr/lib
	at java.base/java.lang.ClassLoader.loadLibrary(ClassLoader.java:2434)
	at java.base/java.lang.Runtime.loadLibrary0(Runtime.java:818)
	at java.base/java.lang.System.loadLibrary(System.java:2006)
	at lab.natives.Natives.loadLibrary(Natives.java:33)
	at com.armmc.app.ArmMCApplication.onCreate(Unknown Source)
	at lab.droid.Droid$8.run(Droid.java:224)
	at lab.droid.Droid.guard(Droid.java:513)
	at lab.droid.Droid.boot(Droid.java:224)
	at lab.droid.Droid.start(Droid.java:58)
	at lab.droid.headless.Main.main(Main.java:70)

D/ArmMCApplication: Log receiver registered
V/FA: AppMeasurementService is starting up.
I/LicenseClient: Local install check failed due to wrong initiating package.
D/LicenseClient: Connecting to the main licensing service...
droid-missing: android.content.Context.bindService()
D/LicenseClient: Retry #1. License check failed with error 'Could not bind with the licensing service: com.android.vending.licensing.ILicensingService'. Next try in 2s...
droid-gms: Install Referrer: no Play referrer on iPhone; reported as an organic App Store install
D/AppCompatDelegate: Checking for metadata for AppLocalesMetadataHolderService : Service not found
droid-gms: Google Play Billing -> StoreKit: products come from App Store Connect (same product ids); purchases carry no Google signature, so check them on your server with Apple
headless: StoreKit observer added
D/WM-PackageManagerHelper: Skipping component enablement for androidx.work.impl.background.systemalarm.RescheduleReceiver
W/DynamiteModule: Local module descriptor class for com.google.android.gms.providerinstaller.dynamite not found.
E/DynamiteModule: Invalid GmsCore APK, remote loading disabled.
I/DynamiteModule: Considering local module com.google.android.gms.providerinstaller.dynamite:0 and remote module com.google.android.gms.providerinstaller.dynamite:0
W/ProviderInstaller: Failed to load providerinstaller module: No acceptable module com.google.android.gms.providerinstaller.dynamite found. Local version is 0 and remote version is 0.
W/ProviderInstaller: Failed to report request stats: java.lang.ClassNotFoundException: com.google.android.gms.common.security.ProviderInstallerImpl
E/ProviderInstaller: Failed to install provider: java.lang.ClassNotFoundException: com.google.android.gms.common.security.ProviderInstallerImpl
W/Firestore: (26.0.2) [GrpcCallProvider]: Failed to update ssl context: S3.g
D/ViewUtils: Could not find method makeOptionalFitsSystemWindows. Oh well...
I/UserMessagingPlatform: Use new ConsentDebugSettings.Builder().addTestDeviceHashedId("4B9EAAA08D8A6E408A0E587FABC4DAD8") to set this as a debug device.
D/UserMessagingPlatform: Stored info not exists: IABTCF_TCString
D/UserMessagingPlatform: Stored info not exists: IABGPP_HDR_GppString
D/UserMessagingPlatform: Stored info not exists: IABGPP_GppSID
D/UserMessagingPlatform: Stored info not exists: IABUSPrivacy_String
W/FA: Cannot log screen view event when the app is in the background.
I/PlayCore: UID: [10042]  PID: [4242] AppUpdateService : requestUpdateInfo(com.armmc.app)
W/FA: Callable skipped the worker queue.
I/PlayCore: UID: [10042]  PID: [4242] AppUpdateService : Initiate binding to the service.
droid-gms: bind com.google.android.play.core.install.BIND_UPDATE_SERVICE (com.android.vending): not available
droid-missing: bindService com.google.android.play.core.install.BIND_UPDATE_SERVICE com.android.vending
I/PlayCore: UID: [10042]  PID: [4242] AppUpdateService : Failed to bind to the service.
droid-gms: advertising ID asked for: none on iPhone, answered as a deleted one (zeros, tracking limited)
W/BillingClient: Client is already in the process of connecting to billing service.
W/BillingManager: Ignoring duplicate billing setup result: Client is already in the process of connecting to billing service.
W/BillingClient: Reconnection failed with result: 5
W/BillingClient: Service disconnected.
I/PlayCore: UID: [10042]  PID: [4242] AppUpdateService : requestUpdateInfo(com.armmc.app)
D/FirebaseSessions: App foregrounded on com.armmc.app
D/FirebaseSessions: Session 521bb6a311cf4797b3334b092697459e has not backgrounded yet
D/FirebaseSessions: No process data for com.armmc.app
I/PlayCore: UID: [10042]  PID: [4242] AppUpdateService : Already connected to the service.
I/PlayCore: UID: [10042]  PID: [4242] AppUpdateService : Initiate binding to the service.
I/PlayCore: UID: [10042]  PID: [4242] AppUpdateService : Failed to bind to the service.
D/FirebaseSessions: Session bbd387f631a54f2b87092cd9086aa1ae has not backgrounded yet
D/FirebaseSessions: No process data map
D/FirebaseSessions: No process data for com.armmc.app
D/FirebaseSessions: Notified CRASHLYTICS of new session 91cb955568024342a5e4ff7831524a45
D/UserMessagingPlatform: Action[clear]: {"keys":["UMP_eids"]}
D/UserMessagingPlatform: Action[write]: {"IABTCF_gdprApplies":0,"UMP_consentModeValues":"4444","IABTCF_CmpSdkID":300}
D/UserMessagingPlatform: Writing to storage: [IABTCF_gdprApplies] 0
D/UserMessagingPlatform: Writing to storage: [UMP_consentModeValues] 4444
D/UserMessagingPlatform: Writing to storage: [IABTCF_CmpSdkID] 300
D/UserMessagingPlatform: Action[write]: {"UMP_cdd":"ChQtMjgzMjk3ODc2MTYzODk4NDA3OBILCPOA1dkGEJjypXE="}
D/UserMessagingPlatform: Writing to storage: [UMP_cdd] ChQtMjgzMjk3ODc2MTYzODk4NDA3OBILCPOA1dkGEJjypXE=
W/Firebase-Installations: Error when communicating with the Firebase Installations server API. HTTP response: [403 Forbidden: {
  "error": {
    "code": 403,
    "message": "Permission denied on the service.",
    "status": "PERMISSION_DENIED",
    "details": [
      {
        "@type": "type.googleapis.com/google.rpc.ErrorInfo",
        "reason": "ACCESS_DENIED",
        "domain": "googleapis.com",
        "metadata": {
          "service": "firebaseinstallations.googleapis.com"
        }
      },
      {
        "@type": "type.googleapis.com/google.rpc.LocalizedMessage",
        "locale": "en-US",
        "message": "Permission denied on the service."
      }
    ]
  }
}
]
W/Firebase-Installations: Firebase options used while communicating with Firebase server APIs: AIzaSyDAAeJwBR7MqkwaiSp3un5EauMbva0Egek, arm-mc, 1:276292879066:android:53a1b69ce6ac66f43e1be3
E/Firebase-Installations: Firebase Installations can not communicate with Firebase server APIs due to invalid configuration. Please update your Firebase initialization process and set valid Firebase options (API key, Project ID, Application ID) when initializing Firebase.
W/FirebaseSessions: Error getting authentication token.
w6.e
	at w6.b.run(Unknown Source)
	at L5.j.run(Unknown Source)
	at A4.c.n(Unknown Source)
	at A4.c.run(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
	at C6.r.run(Unknown Source)
	at java.base/java.lang.Thread.run(Thread.java:840)

D/FirebaseSessions: Fetching settings from server.
E/FirebaseMessaging: Failed to get FIS auth token
java.util.concurrent.ExecutionException: w6.e
	at com.google.android.gms.tasks.Tasks.zza(Unknown Source)
	at com.google.android.gms.tasks.Tasks.await(Unknown Source)
	at C6.w.A(Unknown Source)
	at C6.w.C(Unknown Source)
	at com.google.firebase.messaging.FirebaseMessaging.a(Unknown Source)
	at C6.K.b(Unknown Source)
	at C6.K.run(Unknown Source)
	at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:539)
	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
	at java.base/java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:304)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
	at L5.j.run(Unknown Source)
	at java.base/java.lang.Thread.run(Thread.java:840)
Caused by: w6.e
	at w6.b.run(Unknown Source)
	at L5.j.run(Unknown Source)
	at A4.c.n(Unknown Source)
	at A4.c.run(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
	at C6.r.run(Unknown Source)
	... 1 more

D/FirebaseSessions: Fetched settings: {"app":{"report_upload_variant":2,"native_report_upload_variant":2,"update_required":false,"status":"activated"},"features":{"collect_anrs":true,"collect_reports":true,"collect_metric_kit":false,"collect_build_ids":true,"collect_logged_exceptions":true},"fabric":{"org_id":"6a13ef1b15c9f0f22c8a43ba","bundle_id":"com.armmc.app"},"on_demand_backoff_step_duration_seconds":60,"on_demand_upload_rate_per_minute":10,"cache_duration":188783,"settings_version":3,"app_quality":{"sampling_rate":1,"sessions_enabled":true,"session_timeout_seconds":1800},"on_demand_thread_recording_suspension_enabled":true,"on_demand_backoff_base":1.2}
D/FirebaseSessions: Remote settings cache not expired. Using cached values.
W/FirebaseSessions: Error getting authentication token.
w6.e: Firebase Installations Service is unavailable. Please try again later.
	at w6.c.g(Unknown Source)
	at w6.b.run(Unknown Source)
	at L5.j.run(Unknown Source)
	at A4.c.n(Unknown Source)
	at A4.c.run(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
	at C6.r.run(Unknown Source)
	at java.base/java.lang.Thread.run(Thread.java:840)

D/FirebaseSessions: Session Event Type: SESSION_START
D/FirebaseSessions: Successfully logged Session Start event.
D/BillingManager: Billing client connected successfully
W/RestoreCredentials: lookup failed: d
I/RestoreCredentials: restore key lookup: error
W/StoreUpdater: Play update info unavailable: Failed to bind to the service.
E/DynamiteModule: Invalid GmsCore APK, remote loading disabled.
droid-gms: ads: no iPhone ad codes were given to the converter, so Google's test ads show (they earn nothing)
droid-ads: starting Google's iPhone ads kit (app ca-app-pub-3940256099942544~1458002511)
headless: ads start (test devices , child -1, under age -1, rating , consent false, tracking prompt false)
E/DynamiteModule: Invalid GmsCore APK, remote loading disabled.
I/DynamiteModule: Considering local module com.google.android.gms.ads.dynamite:244410203 and remote module com.google.android.gms.ads.dynamite:0
I/DynamiteModule: Selected local version of com.google.android.gms.ads.dynamite
W/Ads: #007 Could not call remote method. @-1
s3.k: d4.a: Failed to instantiate module class: com.google.android.gms.ads.measurement.DynamiteMeasurementManager
	at b5.b.S(Unknown Source)
	at com.google.android.gms.internal.ads.zzbov.run(Unknown Source)
	at java.base/java.lang.Thread.run(Thread.java:840)
Caused by: d4.a: Failed to instantiate module class: com.google.android.gms.ads.measurement.DynamiteMeasurementManager
	at d4.d.b(Unknown Source)
	... 3 more
Caused by: java.lang.ClassNotFoundException: com.google.android.gms.ads.measurement.DynamiteMeasurementManager
	at java.base/java.lang.ClassLoader.findClass(ClassLoader.java:723)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:592)
	at dalvik.system.BaseDexClassLoader.loadClass(BaseDexClassLoader.java:15)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:525)
	... 4 more

droid-gms: Firebase Cloud Messaging -> APNs: the app's push token is the iPhone's APNs device token; the developer's server sends through APNs (needs the aps-environment entitlement and an APNs key)
headless: push: asked for notifications (allowed), APNs token issued
headless: StoreKit products asked [supporter_subscription]
W/ConfigurationContentLdr: Unable to acquire ContentProviderClient, using default values
E/JobSchedulerCompat: No scheduleAsPackage method available, falling back to schedule
I/FA: Tag Manager is not found and thus will not be used
E/FA: Task exception on worker thread: java.lang.IllegalStateException: Unexpected call on client side: m4.j0.run(Unknown Source)
D/TunnelAccessConfig: Tunnel access policy refreshed: TunnelAccessConfig(blockingEnabled=false, maintenanceMode=false, premiumExempt=true, regionBlocks={})
D/WM-SystemJobScheduler: Scheduling work ID cc7cf1e7-e413-4be5-bd59-45122adc1937Job ID 0
D/WM-PackageManagerHelper: androidx.work.impl.background.systemalarm.RescheduleReceiver enabled
droid-ads: iPhone ads kit started
D/AdMobInitializer: MobileAds initialized. Adapter statuses:
D/AdMobInitializer:   com.google.android.gms.ads.MobileAds: state=READY latency=0ms
D/AdRewardManager: onMobileAdsInitialized — SDK ready, preload can proceed
E/FirebaseMessaging: Failed to get FIS auth token
java.util.concurrent.ExecutionException: w6.e: Firebase Installations Service is unavailable. Please try again later.
	at com.google.android.gms.tasks.Tasks.zza(Unknown Source)
	at com.google.android.gms.tasks.Tasks.await(Unknown Source)
	at C6.w.A(Unknown Source)
	at C6.w.C(Unknown Source)
	at C6.O.b(Unknown Source)
	at C6.O.e(Unknown Source)
	at C6.Q.run(Unknown Source)
	at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:539)
	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
	at java.base/java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:304)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
	at L5.j.run(Unknown Source)
	at java.base/java.lang.Thread.run(Thread.java:840)
Caused by: w6.e: Firebase Installations Service is unavailable. Please try again later.
	at w6.c.g(Unknown Source)
	at w6.b.run(Unknown Source)
	at L5.j.run(Unknown Source)
	at A4.c.n(Unknown Source)
	at A4.c.run(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
	at C6.r.run(Unknown Source)
	... 1 more

D/BillingManager: Total subscription offers returned: 1
D/BillingManager: Offer: basePlanId='apple', offerId='(none)', phases=1, token=apple:supporter_subs...
W/BillingManager: Unknown basePlanId: 'apple'
D/BillingManager: Grouped offers: monthly=0, yearly=0
D/BillingManager: Plans loaded: monthly=null, yearly=null, yearlyTrial=null, promo=null
droid-gms: Purchases on a fresh install: asked the App Store to restore them once (subscriptions and non-consumables); they arrive as purchase updates
headless: StoreKit restore
D/BillingManager: No active subscription found in Google Play
E/FirebaseMessaging: Failed to get FIS auth token
java.util.concurrent.ExecutionException: w6.e: Firebase Installations Service is unavailable. Please try again later.
	at com.google.android.gms.tasks.Tasks.zza(Unknown Source)
	at com.google.android.gms.tasks.Tasks.await(Unknown Source)
	at C6.w.A(Unknown Source)
	at C6.w.C(Unknown Source)
	at C6.O.b(Unknown Source)
	at C6.O.e(Unknown Source)
	at C6.Q.run(Unknown Source)
	at java.base/java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:539)
	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:264)
	at java.base/java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:304)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
	at L5.j.run(Unknown Source)
	at java.base/java.lang.Thread.run(Thread.java:840)
Caused by: w6.e: Firebase Installations Service is unavailable. Please try again later.
	at w6.c.g(Unknown Source)
	at w6.b.run(Unknown Source)
	at L5.j.run(Unknown Source)
	at A4.c.n(Unknown Source)
	at A4.c.run(Unknown Source)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:635)
	at C6.r.run(Unknown Source)
	... 1 more

D/AnnouncementManager: Found 0 unseen announcements
droid-gms: App Store restore finished
droid: 1 widget provider(s) drawing their iPhone widgets
droid-missing: BitmapShader
droid-missing: ImageView.setImageIcon
droid: widget com_armmc_app_widget_ServerWidgetProvider-small drawn 510x510 px, 1 place(s) to tap, in 68 ms
droid: widget com_armmc_app_widget_ServerWidgetProvider-medium drawn 1092x510 px, 1 place(s) to tap, in 36 ms
droid: widget com_armmc_app_widget_ServerWidgetProvider-large drawn 1092x1146 px, 1 place(s) to tap, in 49 ms
D/LicenseClient: Connecting to the main licensing service...
D/LicenseClient: Retry #2. License check failed with error 'Could not bind with the licensing service: com.android.vending.licensing.ILicensingService'. Next try in 2s...
V/FA: onUnbind called for intent. action: com.google.android.gms.measurement.START
D/ProfileInstaller: Installing profile for com.armmc.app
```
