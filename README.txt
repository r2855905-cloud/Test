PAKPATCHER OTA WEBSITE

Files:
- index.html: website landing page
- PakPatcher.ipa: uploaded app
- manifest.plist: OTA manifest template
- assets/app-icon.png: extracted app icon

Detected app metadata:
- Name: Patch Uploader
- Bundle ID: win.mirwani.patcher
- Version: 1.0.0
- Build: 6
- Minimum iOS: 15.0

IMPORTANT SETUP:
1. Upload all files preserving the folder structure to an HTTPS host.
2. Replace YOUR-DOMAIN.example in BOTH index.html and manifest.plist with your real HTTPS domain.
   In manifest.plist, set the IPA URL to https://YOUR-DOMAIN/PakPatcher.ipa
   and the icon URL to https://YOUR-DOMAIN/assets/app-icon.png
   In index.html, update the manifest URL in the INSTALL link.
3. Ensure manifest.plist and PakPatcher.ipa are publicly reachable over HTTPS with correct MIME types.
4. Open the website in Safari on a compatible iPhone/iPad and tap INSTALL.

Signing/distribution:
This template does not sign or modify the IPA. OTA installation requires a valid Apple signature and a distribution/provisioning profile that authorizes the installing device or distribution method. Do not use a certificate unless you are authorized to use it. For public beta distribution, consider TestFlight.

Security:
Do not upload .p12 files, private keys, or certificate passwords to public website hosting.
