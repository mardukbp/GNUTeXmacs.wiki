**Note: When running on OpenSuse 42.3, TeXmacs will still [crash](https://savannah.gnu.org/bugs/?54513), but it is much more stable than it is under other Linux distros**

For some reason, TeXmacs is specially stable when compiled in OpenSuse Leap 42.3. In the following I will show how to install this OS into a directory. No root privileges required. 

It is assumed that you are running some 64-bit Linux distro compiled in the 21st century and that you have some basic knowledge of the Linux command line.

Before continuing, read the [DISCLAIMER](../DISCLAIMER). If you continue reading, it means that you have read the [DISCLAIMER](../DISCLAIMER).

1. [Download proot](https://github.com/proot-me/proot-static-build/releases). Currently, the latest version is `proot_5.1.1_x86_64_rc2`. In the following, I will assume you renamed it `proot`.

2. `chmod +x /path/to/proot`

3. [Download](https://uk.images.linuxcontainers.org/images/opensuse/42.3/amd64/default/) the file `rootfs.tar.xz` corresponding to the root filesystem of OpenSuse 42.3.

4. Extract the files from the archive.

5. `/path/to/proot -S /path/to/rootfs bash`

**From now on, the shell prompt corresponds to the PRoot environment, not to your host OS.**

6. `zypper refresh`

7. `zypper install ca-certificates`

8. `zypper addrepo -f https://download.opensuse.org/repositories/Publishing/openSUSE_Leap_42.3/ publishing`

9. `zypper refresh`

10. `zypper si TeXmacs`

11. `zypper install git glibc-locale`

12. `git clone https://github.com/texmacs/GNUTeXmacs.git -b v1.99.7`

13. `cd GNUTeXmacs`

14. `./configure`

15. `make` (add `-j4` if you have a computer with more than one core)

16. `C-d`

**Now create the following files using your favorite text editor**

Do not forget to adjust the paths accordingly. Also, take into account that all paths are absolute within the OpenSuse filesystem. Your host system knows nothing about TeXmacs. Only the `$HOME` directory is common to both operating systems.

Do not forget to `chmod +x` the following files: `texmacs-launcher`, `suse`, `opensuse-setup`.

`texmacs-launcher`

```bash
#!/usr/bin/env bash

export TEXMACS_PATH=/path/to/GNUTeXmacs/TeXmacs

export TEXMACS_HOME_PATH=$HOME/.TeXmacs

export PATH=$PATH:$TEXMACS_PATH/bin

texmacs "$1"
```

`suse`

```bash
#!/usr/bin/env bash

PROOT=/path/to/proot
ROOTFS=/path/to/rootfs
PROC="-b /proc/self:/proc/self"

if [ "$1" == "-S" ]
then
    $PROOT -S $ROOTFS /path/to/opensuse-setup 
else
    $PROOT $PROC -R $ROOTFS /path/to/opensuse-setup "$1" 
fi
```

`opensuse-setup`

```bash
#!/usr/bin/env bash

RCFILE=$HOME/.opensuse.bashrc

if [[ -z "$@" ]]
then
    /bin/bash --rcfile $RCFILE
else
    /bin/bash --rcfile $RCFILE -ci "$@"
fi
```

`~/.opensuse.bashrc`

```bash
PS1='\[\e[1;34m\][OpenSUSE \W]\$\[\e[0m\] '
```

`~/.local/share/applications/TeXmacs.desktop`

```
[Desktop Entry]
Comment=
Terminal=false
Name=TeXmacs
Exec=/path/to/suse /path/to/texmacs-launcher
Type=Application
Icon=GNU.png
```

For the icon, I use the [GNU logo](https://upload.wikimedia.org/wikipedia/en/thumb/2/22/Heckert_GNU_white.svg/148px-Heckert_GNU_white.svg.png), which must be stored in `~/.local/share/icons`.

If you are using Gnome, press `Alt+F2` and at the prompt type `r`. Now TeXmacs is available in the Gnome Shell launcher.

It is also recommended to setup a keybinding to execute `/path/to/suse /path/to/texmacs-launcher`.

If you want to install [Maxima](./Maxima-and-TeXmacs) or any other program you want to use from TeXmacs do the following:

1. `/path/to/suse -S`

2. `zypper install package`

3. `C-d`

