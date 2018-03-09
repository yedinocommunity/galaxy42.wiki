# Compilation
* Go to https://github.com/moritz-wundke/Boost-for-Android and go step by step.
* If use **QT**, you have other including process:
* * open *.pro file
* * add next lines:
```
INCLUDEPATH += (YOUR_FOLDER)/curl-android/curl-android-ios/curl/include
LIBS += -L(YOUR_FOLDER)/curl-android/curl-android-ios/curl-compile-scripts/obj/local/armeabi-v7a -lcurl
```