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

## At 192 a tile carries a symbol only

A wordmark is never right at this size, for any app. The full logo - symbol plus
the app's name spelled out beside it - reads at 1024, where the artwork is
checked, and turns to mush at 192, where it is actually seen. On a dark tile a
dark wordmark disappears completely.

This is the same failure as shipping a monochrome file as if it were colour:
right in the file, wrong on the phone. Discord, Reddit, Twitch and ChatGPT all
failed this way on 31 Dec; Netflix, Opera and OneDrive passed because their
marks are a shape with a colour and no type.

So: crop the symbol free of the word - the mascot, the Snoo, the glitch, the
knot - and set it larger in the tile. If an app has no symbol without its name,
the icon waits rather than shipping a word nobody can read.

## Drawer batch, verified 31 Dec 2026

Each Play listing opened and its title matched to the label in his drawer.

| App | Package | How |
| --- | --- | --- |
| Amazon Shopping | `com.amazon.mShop.android.shopping` | Play listing |
| Discord | `com.discord` | Play listing |
| Duolingo | `com.duolingo` | Play listing |
| Netflix | `com.netflix.mediaclient` | Play listing |
| OneDrive | `com.microsoft.skydrive` | Play listing |
| Opera | `com.opera.browser` | Play listing |
| Reddit | `com.reddit.frontpage` | Play listing |
| Twitch | `tv.twitch.android.app` | Play listing |
| ChatGPT | `com.openai.chatgpt` | Play listing |
| Roblox | `com.roblox.client` | Play listing |
| Snapchat | `com.snapchat.android` | Play listing |
| Uber | `com.ubercab` | Play listing |
| Minecraft | `com.mojang.minecraftpe` | Play listing |
| Firefox | `org.mozilla.firefox` | Play listing |
| Fortnite | `com.epicgames.fortnite` | Play listing |
| PUBG MOBILE | `com.tencent.ig` | Play listing |
| 8 Ball Pool | `com.miniclip.eightballpool` | Play listing |
| CapCut | `com.lemon.lvoverseas` | Play listing |
| Truecaller | `com.truecaller` | Play listing |
| SHAREit | `com.lenovo.anyshare.gps` | Play listing |

A verified name means the name is right. It does not mean the icon is drawn or
in the package: Snapchat, Fortnite and SHAREit have names but no mark yet, and
a mark traced from a screenshot is worse than a missing icon.

## A mark needs mass

The pack's lighting darkens the edge of every mark so the glass reads as glass. That
is what makes the icons look like they are inside something. It also means a mark
made of thin lines dies at 192: the edge darkening eats the stroke until nothing is
left but a ghost.

Amazon's smile alone was the test case. The shape was right and the colour was right,
and at 192 on the dark tile it was invisible. Setting it bigger did not help, because
the stroke itself was thin. The `a` with the smile worked immediately, because the
letter has body.

So an icon is judged on three things at 192, not two: shape, colour, and **mass**. A
mark made of strokes - a thin arc, a hairline outline, a script wordmark - either
gets a solid form to sit on, or waits. This is the other half of the symbol-only rule:
that one is about what can be read at the size, this one is about what survives the
lighting.

## The mark in the brand's own colour, or colours

The pack carries both, and that is consistent as long as the rule is the brand's own
answer and not ours: Chrome is four colours because Chrome is four colours; Duolingo
is one green because Duolingo is one green; Amazon is one orange because the `a` and
the smile are one orange. A multi-colour mark is not richer than a single-hue one, and
a single-hue mark is not a placeholder for a gradient.

So: take the mark and the colour, or colours, from the brand itself - its design
system, its own site, its app on his phone. Never "improve" a flat mark into a
gradient, and never flatten a multi-colour mark into a tint. Both are the same
mistake: replacing the brand's answer with ours.
