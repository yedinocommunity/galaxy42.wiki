QuickTODO

What to finish soon

* Build MIPS

Would work on Debian MIPS.

Build it for LEDE, problem is with other libc.

* Make CMake more friendly for Native/MSVC regarding libcurl (is there a ready FindCurl.cmake ?) because it creates some invalid entries without a dir (see video-2017-12-29)

Gitian:

* we should build release. maybe without tests. cmake -D.....   (modify ./do or it's flage)

Read https://github.com/yedino/galaxy42/blob/master_proposed/doc/build-gitian-dev.md

* UT

Connect Python RPC tests.

* TUN class

testing all errors?  windows functions error codes...?

* Build ARM

Works by hand on linux host as crosscompile.

platform.hpp


JSON float fix - setlocale - as used in bitcoin, same bitcoin PR; report bug. - https://github.com/yedino/galaxy42/pull/477/files


Todo make it in on-root in Gitian.

# CMake/Build options

Use fully static builds?  Probably no.

There is PR https://github.com/yedino/galaxy42/pull/477  to make some things more dynamic: libc, ... - because - we need to remove -static, because can not build libcurl when libc is fully static, it must be dynamic (or we would need to make special libc and link that one statically but it seems more complicated).

# CMake/Build options

* opt to disable netmodel
* opt to disable backwards


Add comment


- URL="https://swupdate.openvpn.org/community/releases/openvpn-install-2.4.2-I601.exe"                                            
  + URL="https://swupdate.openvpn.org/community/releases/openvpn-install-2.4.4-I601.exe"                                            
    wget "$URL" -P "${SCRIPT_DIR}" --no-check-certificate || fail "Can not download $URL"                                           

that we need to also then modify:



  -       ExecWait "$INSTDIR\share\openvpn-install-2.4.2-I601.exe"                                                                  
  -       Delete "$INSTDIR\share\openvpn-install-2.4.2-I601.exe"                                                                    
  +       File "bin/noarch/openvpn-install-2.4.4-I601.exe"                                                                          
  +       ExecWait "$INSTDIR\share\openvpn-install-2.4.4-I601.exe"                                                                  
  +       Delete "$INSTDIR\share\openvpn-install-2.4.4-I601.exe"                                                                    








Add readme? cjdns code?  cjdns copied code from other devel? (test?)  net platform?

