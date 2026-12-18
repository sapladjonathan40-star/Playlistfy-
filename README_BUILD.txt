PLAYLISTFY ANDROID PROJECT

This is an Android Studio project wrapper for the Playlistfy music-player app.

BUILD THE APK
1. Install Android Studio on a computer.
2. Open this PlaylistfyAndroid folder in Android Studio.
3. Allow Gradle sync and install any requested Android SDK Platform 35 / Build Tools.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. When complete, click "locate" in the Build notification. The debug APK is normally:
   app/build/outputs/apk/debug/app-debug.apk

REQUIREMENTS
- Android Studio with Android Gradle Plugin 8.7.3 support
- JDK 17
- Android SDK Platform 35

APP DETAILS
- Application ID: com.playlistfy.app
- App name: Playlistfy
- Minimum Android: Android 6.0 (API 23)
- Internet permission enabled
- WebView loads the included Playlistfy interface from app assets

MUSIC SOURCE LIMITATION
The current app searches the iTunes Search API and plays the short preview clips made available by that API. It is not connected to Spotify and does not provide Spotify's full-length catalog. Full-length commercial streaming requires a licensed provider and its approved SDK/API and credentials.
