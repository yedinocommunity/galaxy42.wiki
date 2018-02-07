Here we note usable commands, tricks, on Linux - for general use and for Yedino.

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

