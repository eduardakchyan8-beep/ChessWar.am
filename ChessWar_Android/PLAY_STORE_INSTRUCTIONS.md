# 🚀 HOW TO BUILD YOUR APP FOR PLAY STORE 🚀

Because your game is built with **Django (Python)**, your phone cannot run a Django server inside it natively. The fastest and industry-standard way to get your game into the Play Store is a **WebView App**.

I have created the files for you inside `ChessWar_Android`. This app acts like a full-screen, native Android app, but it connects directly to your live `chesswar.am` website. 

### WHAT YOU NEED TO DO:

**Step 1: Host Your Website**
1. You must host your Django project on the internet (like on PythonAnywhere, Heroku, or DigitalOcean) so it has a real URL (e.g., `https://chesswar.am`).
2. Update the URL inside `ChessWar_Android/lib/main.dart` on line 35 to point to your live site!

**Step 2: Install Flutter**
To turn these files into a `.aab` file for the Google Play Store, you need the Flutter compiler:
1. Download Flutter: https://docs.flutter.dev/get-started/install/windows
2. Install Android Studio (needed for Play Store uploading).

**Step 3: Build the App**
Open a terminal in the `ChessWar_Android` folder and run:
`flutter create .`
`flutter pub get`
`flutter build appbundle`

The `appbundle` command will generate a `.aab` file inside `build/app/outputs/bundle/release/app-release.aab`. 
**This is the exact file you upload to the Google Play Console!**
