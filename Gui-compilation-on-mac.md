There had been some problem while compilation/ installation gui on MacOs so i decide to write few words abaut that

summary:
 you need: xcode ,homebrew ,qt(>5.5), qtcreator(optional), nlohman json, libsodium, a lot of patience(or luck)


If you wont compile yout own version of galaxy gui you need:

1) XCode 
Note: 
 f you have older version of MacOs and can't intall it via app store you can find older release heare:
Note:
 after installation of xcode make sure that:
in xcode in: preferences->locations->CommandLineTools is set 
(if it is not the error : Project ERROR: Could not resolve SDK Path for 'macosx' will appere)
just set it.


2) installation homebrew:
use command in terminal:
     /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
than try:
 brew -v- it should show version of homebrew

3)install qt5:
 use:
    brew install qt5
    brew install qt
to install qt
and 
  brew install libsodium to install libsodium

4) download qtcreator:
   qtcreator is my prefered IDE - you could skip this step and try use pure qmake 
  to install qtcreator:
   a)download from here:
      https://info.qt.io/download-qt-for-application-development
   b)install
   c)set version of qt:
     qtcreator->tools->external->configure...->build and run->qt version
   if is not set use :add-> /usr/local/bin/qmake
   chose toolkit for configrured version

   try create and run simple app qt app to test it.

5) download nlohmann json from here:

     https://github.com/nlohmann/json
     and unpack

6) run qt creator and load project simpleGui.pro
     modify simpleGui.pro
     find line with comment "json path for macos"
    and set path to json.hpp(from nlohman/json) 

and build simpleGui...
...and run
you could have problem with link against libsodium - if so - you need to set LIBS flag to link against libsodium

happy building;)


 