Here we note various Tips for using programs, using OS (incl. Linux) - for Yedino and for general use.

# C++ Standard

In Yedino we use C++14;
Check language and functions in:

* https://timsong-cpp.github.io/cppwp/n4140/ - C++14 draft
* "ISO/IEC 14882" - "Reference number ISO/IEC 14882:2014(E)" C++14 official (use newest edit/release)
* http://www.cplusplus.com/reference/
* http://en.cppreference.com

Also interesting: http://eel.is/c++draft/ (but this is OTHER VERSION, e.g. C++17/20).

# Communication

On system we recommend to have Tor (from repo / from F-droid after enabling additional repo).

## XMPP chat

Linux: Install client `Gajim` + `Gajim-omemo` , start, setup account (e.g. register on https://jabb.imm go to plugins, enable `OMEMO plugin`. Enable Tor in options.
Previously we used Pidgin + OTR plugin, but OMEMO seems better.

Android: Install `Conversations` from F-droid (see below), it supports OMEMO too. Enable Tor in options.

## Rocketchat

Preferences:

```
Enable Auto Away = no
Idle Time Limit = 600000   (since this seems to be in milliseconds for some reason...)

Notifications -> on
(duratin) -> 900

sound...
notication in room -> Door
Notification new message -> Highbell
volume 100
```

# Using GIT

## Use Git PGP signature

See also [[manual on PGP signing |https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work]].

Create key (once per ID), configure git to use it (once per repo, or globally)

* Create key: `gpg --gen-key` use options: default (e.g. RSA and RSA), key size 4096 or more for RSA (min. 2048), exp time e.g. `3y` ; Name and email ; 
* `gpg -K` to see your key and see your fingerprint.
* `gpg --fingerprint 0xNNNN` (where NNNN is your key) to see the long ID.
* `git config user.signingkey "NNNNNNNNNNNNNNNN"` (where NNNN... is your long ID), while being in a repo working directory (e.g. after `git clone` of yedino).
* you can use --global to `git config --global ...` to set it as default for all repo not just current repo.

For each commit:
* use option **-S** now, `git commit -S ...`.

After downloading/switching to code from others, always check signatures now in log, like:
* `git log --show-signature`
* or we recommend using alias `GLOG` after configuring .bashrc as in https://github.com/rfree-d/galaxy42/blob/dev/doc/hacking.md (search there `GLOG`)

## Diff

Configuration **git diff whitespace color**:
* ` git config color.diff.whitespace "red reverse"`
* you can check this change in `config` in your local git folder `[your_git_folder]/.git`

# Compiler

See doc/hacking.md to set **compiler** and **ccache**, e.g. https://github.com/rfree-d/galaxy42/blob/dev/doc/hacking.md (search ccache), config your [[.bashrc|https://github.com/yedinocommunity/galaxy42/wiki/Linux-.bashrc]].

As result of ccache programs will build much faster even older versions and even after clean. Configure disk space allowed `ccache -M 2000M` for 2000Megabytes, build e.g. Yedino (`./do`), and
with `ccache -s` see used space; `git clean -xdf` (**careful**, kills uncommitted files!), build again - much faster.

# Cheat sheet

```
ps aux | grep tunserver
ip a   ;   ip r 
```

# System ownership

## Software selection

Software trust/preference from worst to best:

* anything from Adobe
* closed source, payable
* closed source
* OS (debian) official non-free repo, closed source (binary blobs - firmware, downloaders of binary, etc)
* open source
* open source (and we build it)
* OS (debian) official non-free repo, but open source
* OS (debian) official (free) backports
* OS (debian) official (normal official repository)
* gitian deterministic build (and we repeat it)

## Reset root password

* While booting up, in GRUB boot selection use key "e" or other to EDIT an entry,  
find main boot line starting with word **linux**, e.g. "linux /vmlinuz...."
on it's end append text: ` init=/bin/bash` after the last word in that line,
and boot that (e.g. key F10).

* Soon you will be in shell.

* You might assembled RAID if any (but usually no need for this)

* You might assemble LVM with: `vgscan` and `vgchange -a y` (but usually no need for this)

* Mount root "/" as RW mode with `mount / -o remount,rw`.

* Set root password: `passwd root`.

* Do a `sync` and then reboot, e.g. with `reboot` or ctrl+alt+del. It might hang at very end, it's ok. (reboot e.g. SysRq+S,U,B reboot).

## Record desktop

run gtk-recordmydesktop

set Video Quality

click on Advanced button

check Performance -> Encode On the Fly

click on Select Window button

click Record button

# vim editor

Make mouse work normally (copy/paste in a terminal)
```
set mouse-=a
```

# Android

* from Google Store (Play Store) get Hash Calc, or [Hash Droid](https://play.google.com/store/apps/details?id=com.hobbyone.HashDroid) [is broken as of 2018.04]
* get **F-Droid** e.g. install from .apk file from web page  [[Download|https://f-droid.org/en/]] (You must turn on option Setting > Security > Unknown Sources) and write down / check with someone the .apk checksum. Or if you have a trusted aplication for that then check the PGP signature on file (and verify with someone what is their public key fingerprint!).
** Hash of FDroid.apk is sha512=56c0dc4f02546546f8a37259f73d99119a4abd931f314f5a9351834afd0dec86dd8e70ecf249d926f58c9dc650b3b77362e28654cdc74179afc515b2d9b5b316                               

* (from F-Droid) install [OpenKeychain](https://f-droid.org/packages/org.sufficientlysecure.keychain/)
** "create my key" . use any name, any email (it's not checked. it will be visible to others).

* use F-droid app "Xabber" - XMPP/Jabber OTR to transmit the publickey from "OpenKeychain"
* use Google-Store app "Sms To Text" - all SMS - save .csv 
* use F-droid app "Simple Contacts" b Tibor Kaputa - export all contacts to a file

* use F-droid app "Ghost Commander" to navigate files, and to compress/zip files/dirs
* GPG encrypt above files with OpenKeychain

* WhatsApp for encrypted calls and text chats (more popular)
* Signal for encrypted calls and text chats (more secure?)
* Linphone for self-hosted end2end secure person2person phone and text chat
* Plumble for Mumble group chat
