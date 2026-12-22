# Vijayaba Scout LMS — initial Flutter source

This is an untested starter, NOT a finished or deployable LMS or an APK. The supplied logo is included. Blue/gold branding, a 3-second splash, email registration/login, pending approval UI, an admin approval list, and basic text lessons/announcements are scaffolded. The remaining screens are placeholders. Do not enter real member data yet.

## Setup
1. Install Flutter and Android Studio, then create the Android platform project with `flutter create --platforms=android --project-name vijayaba_scout_lms .` in this directory (keep the existing lib, assets and pubspec).
2. Configure a Firebase project and Android app with FlutterFire CLI (`flutterfire configure`); enable Email/Password Authentication and Firestore. Follow the generated platform configuration instructions. This starter has not been run or tested here.
3. A production backend with properly enforced access control is REQUIRED before use. Do not enable public database access. No database access rules or trusted admin provisioning are included. The role field must be protected against user modification; only a trusted administrator should assign the admin role. Have a qualified developer implement and test access controls before collecting data.
4. Run `flutter pub get`, then `flutter run` on an Android device. Once configured and tested, `flutter build apk --release` builds an APK.

## Not yet implemented
Scout ID login, secure admin provisioning, approval rejection, full profile and parental consent uploads, private file storage, Sinhala translations, MCQ exams and retakes, badge evidence, attendance/QR, messaging, push notifications, PDF/Excel exports, certificate generation, video upload, and production testing. Firebase storage and hosting may incur costs; check current pricing and quotas before enabling. No live Firebase project has been created or connected by this assistant.
