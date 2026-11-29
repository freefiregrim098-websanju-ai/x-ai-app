X AI - Android Studio source prototype

Included: black/red mobile interface, image upload preview for video prompts, prompt preparation screens for image and 3D concepts, assistant demo, browser voice input where supported, Android WebView wrapper.

IMPORTANT: AI outputs are NOT live in this prototype. Video generation, image generation, true 3D mesh creation and live chat require a backend and AI service API credentials. Do not embed secret API keys in APK code.

Build APK:
1. Download/install Android Studio.
2. Open this project folder (XAI / x_ai_project).
3. Allow Gradle sync and install requested Android SDK (compile SDK 35).
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Locate app/build/outputs/apk/debug/app-debug.apk.

Voice input may be unsupported in some Android WebViews. Test on device.
