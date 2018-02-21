# Compilation
* Go to https://github.com/moritz-wundke/Boost-for-Android and go step by step.
* If use **QT**, you have other including process:
* * open *.pro file
* * add next lines:
```
android:
{
    INCLUDEPATH += /home/jakub/Boost-for-Android/build/out/armeabi-v7a/include/boost-1_66/

    //(example for armeabi-v7a (replace all armeabi-v7a other name))
    equals(ANDROID_TARGET_ARCH, armeabi-v7a){
        LIBS += -L/(YOUR_BOOST_ANDROID_FOLDER)/build/out/armeabi-v7a/lib -lboost_system-clang-mt-a32-1_66 /*(this name can be other, you must check)*/
    }
}
```
# Problems
### if you have problem `undefined reference to 'std::logic_error::logic_error(char const*)'` 
* you must add line to above script:
`LIBS += -L/(NDK_ROOT)/sources/cxx-stl/llvm-libc++/libs/armeabi-v7a -lc++_shared  /*example for armeabi-v7a*/`

### if you have problem with run apk, propably miss **libc++_shared.so**:
(you can check problem in `./adb logcat`)
* in **QT** in *.pro file add line: `ANDROID_EXTRA_LIBS *= (NDK_ROOT)/sources/cxx-stl/llvm-libc++/libs/armeabi-v7a/libc++_shared.so  /*example for armeabi-v7a*/`