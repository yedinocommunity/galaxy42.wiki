## new gui looks like 8.11.2017:
!["gui #8.11.2017"](https://github.com/yedinocommunity/pictures/blob/master/gui-08.11.png)



Gui is based on Qt Framewok .
It is fully independent application and uses Tcp/Ip to communicate with galaxy node.
Commands are based on json( List of commands soon).

## Installation:

To prepare gui you need go into folder /src-gui/



type 'qmake' - to configure project,than

type 'make' - to build project

binary file produced by this build is produced in 'build/release/'


go to 'build/release' and run './simpleGui'

if tunserver elf is on - GUI will login tunserver and will be ready to work


Main Window using dock widget to separate main functionalities of program
now it is; 
1) quick start dock - to easy and fast create connections
2) peer list - to manage known peers
3) debug (under construction) - show full commands of rpc.
![](https://raw.githubusercontent.com/yedinocommunity/pictures/master/main_window.png)
![](https://raw.githubusercontent.com/yedinocommunity/pictures/master/main_window2.png)
....


setting of rpc connection betwen gui and node you can reach by clicking file/setting
![](https://raw.githubusercontent.com/yedinocommunity/pictures/master/dialog.png)


