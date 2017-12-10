# System ownership

## Reset root password

While booting up, in GRUB boot selection use key "e" or other to EDIT an entry,  
find main boot line starting with word **linux**, e.g. "linux /vmlinuz...."
on it's end append text: `init=/bin/bash` and boot that (e.g. key F10).

Soon you will be in shell.

Assembled RAID if any.

Assemble LVM with: `vgscan` and `vgchange -a y`.

Mount root "/" as RW mode with `mount / -o remount,rw`.

Set root password: `passwd root`.

Do a `sync` and then reboot, e.g. with `reboot` or ctrl+alt+del. It might hang at very end, it's ok. (reboot e.g. SysRq+S,U,B reboot).

