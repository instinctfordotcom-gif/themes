# Package names: the rule

An MTZ maps an icon to an app by the **package name in the file path**:
`res/drawable-xxhdpi/<package>.png`. Nothing else links the picture to the app.

**A wrong package name does not fail.** The theme installs, applies, and the app
simply keeps its stock icon. There is no error, no log line on the phone, and
nothing on the page. It is the most expensive kind of mistake in this repo,
because the person who installed it blames the pack.

So, before any icon goes into a package:

1. **Store app** - open its Google Play listing and take the `id=` from the URL.
   That is the package the app installs under. Do not use a name from memory,
   from a screenshot, or from another icon pack.
2. **An app we built ourselves** - read the `package` attribute out of
   `AndroidManifest.xml` inside the built APK. On-device truth, one command.
3. **A system app** - the name must be read off the phone itself (App info, or
   the package list on the device). HyperOS does not use the AOSP names, so a
   plausible-looking `com.android.*` is a guess, and a guess here is a silent
   no-op. Until it is read off the phone, the icon stays out of the package.
4. **A name that has already applied on the phone** - if an icon shipped in a
   package that visibly worked on this device, that name is verified by the
   device itself and can be reused.

Nothing ships on "it's probably". A smaller package where every name is true
beats a bigger one where some icons quietly never appear.

## What is in the current package (17)

| app | package | verified by |
| --- | --- | --- |
| Chrome | `com.android.chrome` | applied on the phone (test package) |
| Spotify | `com.spotify.music` | applied on the phone (test package) |
| Play Store | `com.android.vending` | Play listing |
| Camera | `com.android.camera` | applied on the phone (test package) |
| WhatsApp | `com.whatsapp` | applied on the phone (test package) + Play listing |
| Instagram | `com.instagram.android` | applied on the phone (test package) + Play listing |
| YouTube | `com.google.android.youtube` | applied on the phone (test package) + Play listing |
| Gmail | `com.google.android.gm` | Play listing |
| Maps | `com.google.android.apps.maps` | Play listing |
| Facebook | `com.facebook.katana` | Play listing |
| TikTok | `com.zhiliaoapp.musically` | Play listing |
| Telegram | `org.telegram.messenger` | Play listing |
| Pinterest | `com.pinterest` | Play listing |
| PayPal | `com.paypal.android.p2pmobile` | Play listing |
| Files | `com.google.android.apps.docs` | Play listing |
| Kin | `com.instinct.kin.game` | `AndroidManifest.xml` in the built APK |
| Sleeve | `com.instinct.sleeve` | `AndroidManifest.xml` in the built APK |

## What is deliberately not in the package

Phone, Messages, Gallery, Settings, Clock, Calendar, Music and Calculator are
drawn and ready. Their package names have not been read off the phone, and
HyperOS does not use the AOSP names, so every candidate is a guess. They go in
as soon as the names are read.

Blockroom (`com.instinct.ironborders`, read from its APK) is verified but its
launcher icon is not a raster in the APK, so its mark is not lifted yet.
