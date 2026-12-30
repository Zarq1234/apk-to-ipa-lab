# Missing parts: Anvil-MC

Stopped by: nothing in the translator; Google's integrity or licence check is flagged, not faked, so that check fails on iPhone. Fixable: no, by design.

com.armmc.app 2.4.4 · converted 2026-12-30 17:33 UTC · [run](https://github.com/Zarq1234/apk-to-ipa-lab/actions/runs/52793347784)

**4 Android parts called but not translated; 13 native libraries; 99.6% of Android uses covered**

These are the parts of the app the translator could not turn into working iPhone code. To get them covered, copy the block at the end and send it to Claude.

## Phone-wide jobs that became part of iPhone

- Home screen widgets: iPhone widgets (small, medium, large). They show what the app last drew, refreshed when the app draws again or every 15 minutes; a tap opens the app at what was tapped (a button that works quietly on Android, like 'add one', opens the app too). Moving parts (lists that scroll, flipping pages, clocks that tick) show as a still picture. Needs a Mac build (the widget part is Swift).

## Phone-wide jobs iPhone keeps to Apple

The app keeps its other features; these jobs can't be done by any iPhone app.

- Quick settings tile: iPhone's Control Center takes no tiles from this app.

## Called while running, not translated

The app really used these on the Linux test run; each one did nothing and returned an empty value.

- `android.content.Context.bindService()` (1x)
- `bindService com.google.android.play.core.install.BIND_UPDATE_SERVICE com.android.vending` (1x)
- `BitmapShader` (1x)
- `ImageView.setImageIcon` (1x)

## In the app's code but not reached on the test run

These are stand-ins too; they matter when a screen the test didn't open uses them.

- `android.opengl.GLException.<init>` from livekit.org.webrtc.EglBase14Impl.createEglContext, livekit.org.webrtc.EglBase14Impl.createSurfaceInternal
- `android.text.Annotation.getKey()` from q2.X.a, C6.t.u
- `android.text.Annotation.getValue()` from q2.X.a, C6.t.u
- `android.app.Activity.requestDragAndDropPermissions()` from n.B.a, n.B.b
- `android.app.ApplicationExitInfo.getImportance()` from l2.s.invoke, H.b.c
- `android.app.ApplicationExitInfo.getProcessName()` from r1.c.f, l2.s.invoke
- `android.app.ApplicationExitInfo.getReason()` from r1.c.a, d2.c7.invoke
- `android.app.ApplicationExitInfo.getTimestamp()` from r1.c.b, l2.s.invoke
- `android.content.pm.PackageManager.requestChecksums()` from C4.a.s, C4.a.t
- `android.graphics.Paint.isElegantTextHeight()` from R.c.hashCode, R.c.toString
- `android.media.AudioRecordingConfiguration.getAudioDevice()` from livekit.org.webrtc.audio.WebRtcAudioRecord.logActiveRecordingConfigs, livekit.org.webrtc.audio.WebRtcAudioRecord.verifyAudioConfig
- `android.media.AudioRecordingConfiguration.getClientAudioSessionId()` from livekit.org.webrtc.audio.WebRtcAudioRecord.logActiveRecordingConfigs, livekit.org.webrtc.audio.WebRtcAudioRecord.verifyAudioConfig
- `android.media.AudioRecordingConfiguration.getClientAudioSource()` from livekit.org.webrtc.audio.WebRtcAudioRecord.logActiveRecordingConfigs, livekit.org.webrtc.audio.WebRtcAudioRecord.verifyAudioConfig
- `android.media.AudioRecordingConfiguration.getClientFormat()` from livekit.org.webrtc.audio.WebRtcAudioRecord.logActiveRecordingConfigs, livekit.org.webrtc.audio.WebRtcAudioRecord.verifyAudioConfig
- `android.media.AudioRecordingConfiguration.getFormat()` from livekit.org.webrtc.audio.WebRtcAudioRecord.logActiveRecordingConfigs, livekit.org.webrtc.audio.WebRtcAudioRecord.verifyAudioConfig
- `android.media.metrics.TrackChangeEvent$Builder.setTrackState()` from com.google.android.gms.internal.ads.a.s, com.google.android.gms.internal.ads.a.x
- `android.view.KeyEvent.getKeyData()` from m.l.g, m.l.h
- `android.view.View.getDrawingCache()` from com.google.android.gms.internal.ads.zzbsc.zzb, com.google.android.gms.internal.ads.zzbxp.zzg
- `android.view.View.onVisibilityAggregated()` from com.armmc.app.ui.components.BlockTrackView.onVisibilityAggregated, com.armmc.app.ui.servers.empty.BlockPhoneView.onVisibilityAggregated
- `android.view.WindowInsets.getRoundedCorner()` from C4.a.D, C4.a.o
- `android.widget.TextView.getTextClassifier()` from n.X.getTextClassifier, n.s.getTextClassifier
- `android.widget.TextView.onSelectionChanged()` from com.armmc.app.ui.servers.MotdEditText.onSelectionChanged, com.armmc.app.ui.files.ConfigEditText.onSelectionChanged
- `android.widget.TextView.setImeHintLocales()` from com.google.android.material.timepicker.ChipTextInputComboView.<init>, com.google.android.material.timepicker.ChipTextInputComboView.onConfigurationChanged
- `android.widget.TextView.setTextClassifier()` from n.X.setTextClassifier, n.s.setTextClassifier
- `android.accessibilityservice.AccessibilityServiceInfo.getSettingsActivityName()` from Y4.t.c
- `android.adservices.measurement.MeasurementManager.get()` from L0.c.d
- `android.adservices.measurement.MeasurementManager.getMeasurementApiStatus()` from L0.c.v
- `android.adservices.measurement.MeasurementManager.registerSource()` from L0.c.x
- `android.adservices.measurement.MeasurementManager.registerTrigger()` from L0.c.w
- `android.adservices.topics.EncryptedTopic.getEncapsulatedKey()` from M0.d.k
- `android.adservices.topics.EncryptedTopic.getEncryptedTopic()` from M0.d.j
- `android.adservices.topics.EncryptedTopic.getKeyIdentifier()` from M0.d.c
- `android.adservices.topics.GetTopicsRequest$Builder.build()` from L0.c.i
- `android.adservices.topics.GetTopicsRequest$Builder.setAdsSdkName()` from L0.c.g
- `android.adservices.topics.GetTopicsRequest$Builder.setShouldRecordObservation()` from L0.c.h
- `android.adservices.topics.GetTopicsResponse.getEncryptedTopics()` from M0.d.d
- `android.adservices.topics.GetTopicsResponse.getTopics()` from L0.c.u
- `android.adservices.topics.Topic.getModelVersion()` from L0.c.B
- `android.adservices.topics.Topic.getTaxonomyVersion()` from L0.c.c
- `android.adservices.topics.Topic.getTopicId()` from L0.c.b
- ... and 202 more (all in gaps.json)

## Android classes the runtime lacks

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
- android.app.Notification$ProgressStyle$Segment (3)
- android.credentials.CredentialManager (3)
- android.credentials.GetCredentialRequest$Builder (3)
- android.net.wifi.p2p.WifiP2pGroup (3)
- android.renderscript.Allocation (3)
- android.view.ScrollFeedbackProvider (3)
- android.webkit.TracingController (3)
- android.accessibilityservice.AccessibilityServiceInfo (2)
- android.adservices.topics.GetTopicsResponse (2)
- android.adservices.topics.TopicsManager (2)
- android.content.pm.ApkChecksum (2)
- android.credentials.CreateCredentialException (2)
- android.credentials.Credential (2)
- android.credentials.GetCredentialException (2)
- android.database.AbstractWindowedCursor (2)
- android.graphics.drawable.AnimatedStateListDrawable (2)
- android.graphics.text.PositionedGlyphs (2)
- android.media.AudioRouting (2)
- ... and 23 more (all in gaps.json)

## Java parts missing on iPhone

- backport  org/threeten/bp/ (java.time: the ThreeTen backport, BSD licence)
- NO HELPER  java/util/PriorityQueue.<init>(Ljava/util/Comparator;)V  x1
- NO HELPER  java/util/zip/ZipEntry.getCreationTime()Llab/nio/file/attribute/FileTime;  x4
- NO HELPER  java/util/zip/ZipEntry.getLastAccessTime()Llab/nio/file/attribute/FileTime;  x4
- NO HELPER  java/util/zip/ZipEntry.getLastModifiedTime()Llab/nio/file/attribute/FileTime;  x4
- NO HELPER  java/util/zip/ZipEntry.setCreationTime(Llab/nio/file/attribute/FileTime;)Ljava/util/zip/ZipEntry;  x3
- NO HELPER  java/util/zip/ZipEntry.setLastAccessTime(Llab/nio/file/attribute/FileTime;)Ljava/util/zip/ZipEntry;  x3
- NO HELPER  java/util/zip/ZipEntry.setLastModifiedTime(Llab/nio/file/attribute/FileTime;)Ljava/util/zip/ZipEntry;  x3
- class not in rt  javax/microedition/khronos/egl/EGL10  x57
- class not in rt  javax/microedition/khronos/egl/EGLContext  x3
- javax.naming.directory.InitialDirContext	1 app classes, e.g. d7.q0
- java.util.concurrent.atomic.LongAdder	1 app classes, e.g. d7.t1
- reflection java.util.function.BiFunction	1 app classes, e.g. f7.f
- reflection java.security.AlgorithmConstraints	1 app classes, e.g. f7.f

## Google Play services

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

## Native libraries

- `libarmor.so`
- `libc++_shared.so`
- `libcrashguard.so`
- `libdatachannel-java-148c8243165d.so`
- `libdatachannel-java-58ea2a31eff2.so`
- `libdatachannel-java-9d85767b059e.so`
- `libdatachannel-java-a4d2f2f59d09.so`
- `libdatastore_shared_counter.so`
- `libfrp.so`
- `libjnidispatch.so`
- `libjrelauncher.so`
- `liblkjingle_peerconnection_so.so`
- `libstatx_shim.so`

```
libarmor.so: code 10 KB, data 8 KB, 15 pointers, 2 exports, ADRP re-aimed 13, canary loads 0, thread pointer stubs 8, unwind table fixes 0
libc++_shared.so: code 1298 KB, data 90 KB, 4363 pointers, 2335 exports, ADRP re-aimed 1947, canary loads 0, thread pointer stubs 0, unwind table fixes 1
  note: x18 (cleared by Apple's kernel): 2 instructions moved to stubs that keep it per thread
libcrashguard.so: code 3 KB, data 37 KB, 13 pointers, 3 exports, ADRP re-aimed 16, canary loads 0, thread pointer stubs 1, unwind table fixes 0
libdatachannel-java-148c8243165d.so: code 8649 KB, data 656 KB, 40364 pointers, 15533 exports, ADRP re-aimed 17424, canary loads 0, thread pointer stubs 1330, unwind table fixes 302
  note: lookup tables of distances into the writable data (switches that pick a pointer): 3 re-aimed
  note: x18 (cleared by Apple's kernel): 2 instructions moved to stubs that keep it per thread
  note: 1 data labels inside pointers, set from the data start
libdatachannel-java-58ea2a31eff2.so: code 8611 KB, data 659 KB, 40303 pointers, 15498 exports, ADRP re-aimed 17442, canary loads 0, thread pointer stubs 1307, unwind table fixes 296
  note: lookup tables of distances into the writable data (switches that pick a pointer): 3 re-aimed
  note: x18 (cleared by Apple's kernel): 2 instructions moved to stubs that keep it per thread
  note: 1 data labels inside pointers, set from the data start
libdatachannel-java-9d85767b059e.so: code 8654 KB, data 657 KB, 40377 pointers, 15542 exports, ADRP re-aimed 17433, canary loads 0, thread pointer stubs 1336, unwind table fixes 302
  note: lookup tables of distances into the writable data (switches that pick a pointer): 3 re-aimed
  note: x18 (cleared by Apple's kernel): 2 instructions moved to stubs that keep it per thread
  note: 1 data labels inside pointers, set from the data start
libdatachannel-java-a4d2f2f59d09.so: code 8694 KB, data 659 KB, 40486 pointers, 15599 exports, ADRP re-aimed 17496, canary loads 0, thread pointer stubs 1356, unwind table fixes 307
  note: lookup tables of distances into the writable data (switches that pick a pointer): 3 re-aimed
  note: x18 (cleared by Apple's kernel): 2 instructions moved to stubs that keep it per thread
  note: 1 data labels inside pointers, set from the data start
libdatastore_shared_counter.so: code 4 KB, data 17 KB, 18 pointers, 9 exports, ADRP re-aimed 20, canary loads 0, thread pointer stubs 1, unwind table fixes 0
libfrp.so: code 8491 KB, data 6616 KB, 68048 pointers, 81 exports, ADRP re-aimed 61118, canary loads 0, thread pointer stubs 3, unwind table fixes 0
  note: 40 raw system calls (svc): Linux system calls do not exist on iOS
libjnidispatch.so: code 148 KB, data 6 KB, 139 pointers, 151 exports, ADRP re-aimed 206, canary loads 0, thread pointer stubs 0, unwind table fixes 0
  note: x18 (cleared by Apple's kernel): 3 instructions moved to stubs that keep it per thread
libjrelauncher.so: code 23 KB, data 157 KB, 99 pointers, 9 exports, ADRP re-aimed 101, canary loads 0, thread pointer stubs 15, unwind table fixes 0
  note: Java functions called the Android way (stack arguments in 8-byte slots, small return values widened): 2
liblkjingle_peerconnection_so.so: code 7380 KB, data 165 KB, 10825 pointers, 226 exports, ADRP re-aimed 4999, canary loads 0, thread pointer stubs 832, unwind table fixes 1
  note: x18 (cleared by Apple's kernel): 4 instructions moved to stubs that keep it per thread
  note: Java functions called the Android way (stack arguments in 8-byte slots, small return values widened): 42
```

## Send this back

Copy everything in the box and send it to Claude to get these parts into the translator.

```text
APK2IPA missing-parts feedback v1
app: Anvil-MC | package com.armmc.app | version 2.4.4 | sdk 26-36
converter: 03c802b7be | 2026-12-30 17:33 UTC | https://github.com/Zarq1234/apk-to-ipa-lab/actions/runs/52793347784
summary: 4 Android parts called but not translated; 13 native libraries; 99.6% of Android uses covered
verdict: Stopped by: nothing in the translator; Google's integrity or licence check is flagged, not faked, so that check fails on iPhone. Fixable: no, by design.
called-missing:
  android.content.Context.bindService() x1
  bindService com.google.android.play.core.install.BIND_UPDATE_SERVICE com.android.vending x1
  BitmapShader x1
  ImageView.setImageIcon x1
reached-not-called:
  android.opengl.GLException.<init>
  android.text.Annotation.getKey()
  android.text.Annotation.getValue()
  android.app.Activity.requestDragAndDropPermissions()
  android.app.ApplicationExitInfo.getImportance()
  android.app.ApplicationExitInfo.getProcessName()
  android.app.ApplicationExitInfo.getReason()
  android.app.ApplicationExitInfo.getTimestamp()
  android.content.pm.PackageManager.requestChecksums()
  android.graphics.Paint.isElegantTextHeight()
  android.media.AudioRecordingConfiguration.getAudioDevice()
  android.media.AudioRecordingConfiguration.getClientAudioSessionId()
  android.media.AudioRecordingConfiguration.getClientAudioSource()
  android.media.AudioRecordingConfiguration.getClientFormat()
  android.media.AudioRecordingConfiguration.getFormat()
  android.media.metrics.TrackChangeEvent$Builder.setTrackState()
  android.view.KeyEvent.getKeyData()
  android.view.View.getDrawingCache()
  android.view.View.onVisibilityAggregated()
  android.view.WindowInsets.getRoundedCorner()
  android.widget.TextView.getTextClassifier()
  android.widget.TextView.onSelectionChanged()
  android.widget.TextView.setImeHintLocales()
  android.widget.TextView.setTextClassifier()
  android.accessibilityservice.AccessibilityServiceInfo.getSettingsActivityName()
  android.adservices.measurement.MeasurementManager.get()
  android.adservices.measurement.MeasurementManager.getMeasurementApiStatus()
  android.adservices.measurement.MeasurementManager.registerSource()
  android.adservices.measurement.MeasurementManager.registerTrigger()
  android.adservices.topics.EncryptedTopic.getEncapsulatedKey()
  android.adservices.topics.EncryptedTopic.getEncryptedTopic()
  android.adservices.topics.EncryptedTopic.getKeyIdentifier()
  android.adservices.topics.GetTopicsRequest$Builder.build()
  android.adservices.topics.GetTopicsRequest$Builder.setAdsSdkName()
  android.adservices.topics.GetTopicsRequest$Builder.setShouldRecordObservation()
  android.adservices.topics.GetTopicsResponse.getEncryptedTopics()
  android.adservices.topics.GetTopicsResponse.getTopics()
  android.adservices.topics.Topic.getModelVersion()
  android.adservices.topics.Topic.getTaxonomyVersion()
  android.adservices.topics.Topic.getTopicId()
  ... and 202 more
missing-classes:
  android.opengl.GLException (19)
  android.media.metrics.TrackChangeEvent$Builder (17)
  android.media.AudioRecordingConfiguration (16)
  android.app.ApplicationExitInfo (15)
  android.media.metrics.PlaybackMetrics$Builder (14)
  android.app.Notification$ProgressStyle (8)
  android.media.metrics.PlaybackErrorEvent$Builder (6)
  android.media.metrics.PlaybackSession (6)
  android.text.Annotation (6)
  android.adservices.measurement.MeasurementManager (4)
  android.adservices.topics.GetTopicsRequest$Builder (4)
  android.credentials.CreateCredentialRequest$Builder (4)
  android.credentials.CredentialOption$Builder (4)
  android.graphics.drawable.AnimatedImageDrawable (4)
  android.media.LoudnessCodecController (4)
  android.media.metrics.NetworkEvent$Builder (4)
  android.media.metrics.PlaybackStateEvent$Builder (4)
  android.media.projection.MediaProjection (4)
  android.renderscript.ScriptIntrinsicBlur (4)
  android.adservices.topics.EncryptedTopic (3)
  android.adservices.topics.Topic (3)
  android.app.BroadcastOptions (3)
  android.app.Notification$ProgressStyle$Segment (3)
  android.credentials.CredentialManager (3)
  android.credentials.GetCredentialRequest$Builder (3)
  android.net.wifi.p2p.WifiP2pGroup (3)
  android.renderscript.Allocation (3)
  android.view.ScrollFeedbackProvider (3)
  android.webkit.TracingController (3)
  android.accessibilityservice.AccessibilityServiceInfo (2)
  ... and 33 more
java:
  backport  org/threeten/bp/ (java.time: the ThreeTen backport, BSD licence)
  NO HELPER  java/util/PriorityQueue.<init>(Ljava/util/Comparator;)V  x1
  NO HELPER  java/util/zip/ZipEntry.getCreationTime()Llab/nio/file/attribute/FileTime;  x4
  NO HELPER  java/util/zip/ZipEntry.getLastAccessTime()Llab/nio/file/attribute/FileTime;  x4
  NO HELPER  java/util/zip/ZipEntry.getLastModifiedTime()Llab/nio/file/attribute/FileTime;  x4
  NO HELPER  java/util/zip/ZipEntry.setCreationTime(Llab/nio/file/attribute/FileTime;)Ljava/util/zip/ZipEntry;  x3
  NO HELPER  java/util/zip/ZipEntry.setLastAccessTime(Llab/nio/file/attribute/FileTime;)Ljava/util/zip/ZipEntry;  x3
  NO HELPER  java/util/zip/ZipEntry.setLastModifiedTime(Llab/nio/file/attribute/FileTime;)Ljava/util/zip/ZipEntry;  x3
  class not in rt  javax/microedition/khronos/egl/EGL10  x57
  class not in rt  javax/microedition/khronos/egl/EGLContext  x3
  javax.naming.directory.InitialDirContext	1 app classes, e.g. d7.q0
  java.util.concurrent.atomic.LongAdder	1 app classes, e.g. d7.t1
  reflection java.util.function.BiFunction	1 app classes, e.g. f7.f
  reflection java.security.AlgorithmConstraints	1 app classes, e.g. f7.f
native:
  libarmor.so
  libc++_shared.so
  libcrashguard.so
  libdatachannel-java-148c8243165d.so
  libdatachannel-java-58ea2a31eff2.so
  libdatachannel-java-9d85767b059e.so
  libdatachannel-java-a4d2f2f59d09.so
  libdatastore_shared_counter.so
  libfrp.so
  libjnidispatch.so
  libjrelauncher.so
  liblkjingle_peerconnection_so.so
  libstatx_shim.so
iphone-parts:
  Home screen widgets
kept-to-apple:
  Quick settings tile
end
```
