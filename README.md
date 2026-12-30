# Monke Blades: build and play
Need: Android Studio (with SDK and Platform-Tools), Node.js 18+, a Quest with developer mode on, a free GitHub account.

1. Host: make a repo named YOURNAME.github.io, upload everything here (including .nojekyll and .well-known), enable Pages.
2. Test: open https://YOURNAME.github.io in the Quest browser and press Enter VR. Fix problems here before packaging.
3. Make the Android project, in an empty folder:
   npm install -g @meta-quest/bubblewrap-cli
   bubblewrap init --manifest=https://YOURNAME.github.io/manifest.webmanifest --metaquest
   Choose app mode "immersive", say no to billing, note the package name and keystore passwords.
4. Get the fingerprint: keytool -list -v -keystore android.keystore
   Put it (SHA256) and the package name in .well-known/assetlinks.json and re-upload. Without this the app will not launch.
5. Open the folder in Android Studio. If voice is silent, add to app/src/main/AndroidManifest.xml:
   <uses-permission android:name="android.permission.RECORD_AUDIO"/>
   Build > Generate Signed App Bundle / APK > APK, using android.keystore (or run: bubblewrap build).
6. Install: adb install path/to/the-signed.apk (it appears under Unknown Sources).

Multiplayer: no server setup. It uses the free public PeerJS broker. Everyone using the same room code meets (max 8).
The APK uses room "jungle"; change value=jungle and ||'jungle' in index.html for a private room.
Some networks block peer-to-peer; then add a TURN server in the Peer options.

Controls: push off surfaces with your hands to move; hold grip for a sword and swing; right stick snap turns.
Tuning: ARM (arm length) and BOOST (jump strength) near the top of the script.
Game edits only need a re-upload, not a new APK.
