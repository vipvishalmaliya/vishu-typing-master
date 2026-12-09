# VISHU TYPING MASTER

Premium Dark (Black + Blue) cross-platform typing practice starter project.

## Features in this starter
- Responsive Android/Windows interface
- English and Hindi Unicode practice
- Song lyrics, Government Exam and Custom Text modes
- 1–60 minute countdown; timer auto-finishes at zero
- WPM, accuracy, errors and result summary
- YouTube embed field (some videos block embedding)
- Progress counters saved locally on the device
- GitHub Actions builds a debug Android APK and Windows EXE installer

## Upload from your phone to GitHub
1. Download and extract this ZIP on your phone.
2. Sign in at https://github.com and create a repository named `vishu-typing-master`.
3. In the new repository choose **Add file → Upload files**.
4. Upload all extracted files and folders, preserving folder structure. Ensure hidden `.github/workflows/build.yml` is included. If mobile upload hides dot-folders, use GitHub web desktop mode or upload the workflow separately using Add file → Create new file with path `.github/workflows/build.yml`.
5. Commit the files to the `main` branch.

## Build APK and EXE
1. Open the repository's **Actions** tab and enable Actions if asked.
2. Select **Build Android APK and Windows EXE** and tap **Run workflow**, or wait for the push-triggered run.
3. Wait for both jobs to finish successfully.
4. Open the completed workflow run and download the two Artifacts: `VISHU-TYPING-MASTER-Android-APK` and `VISHU-TYPING-MASTER-Windows-EXE`.
5. Extract the artifact ZIP. Install the APK on Android (allow installation from that download source). Run the EXE on Windows.

## Important limitations
- APK is a **debug APK** for testing, not a signed Play Store release. A release build needs signing keys/secrets.
- Windows EXE is unsigned; Windows SmartScreen may warn.
- Hindi Unicode entry depends on a Hindi keyboard/IME being enabled on the device.
- Full Kruti Dev 010 and Remington Gail conversion is not yet implemented; it requires verified mapping logic and appropriate font files. The selector is informational only in this starter.
- Exam passages are sample practice text, not official exam content or official scoring rules.
- Lyrics must be user-supplied/authorized. YouTube uses the official embed player and some videos disallow embedding.
- Progress is local to each device; accounts/cloud sync, AdMob, premium payments, multiplayer, and timestamp-synced lyrics are future work.

## Local build (computer)
```bash
npm install
npm run build
npx cap add android
npx cap sync android
```
Windows desktop:
```bash
npm run desktop:dev
npm run desktop:build
```
