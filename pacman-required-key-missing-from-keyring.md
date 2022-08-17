pacman required key missing from keyring
(https://bbs.archlinux.org/viewtopic.php?id=187746)

<pre>
pacman-key --init
pacman-key --populate
pacman-key --refresh-keys
pacman -Sy archlinux-keyring
</pre>