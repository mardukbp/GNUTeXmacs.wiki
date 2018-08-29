The [Nix package manager](https://nixos.org/nix/) works in all Linux distros, in macOS and [reportedly](https://www.reddit.com/r/NixOS/comments/64xyd7/nix_package_manager_works_flawlessly_in_windows/) also on Windows 10 with the Windows Linux Subsystem.

At the moment, it can be used to install TeXmacs 1.99.2, which is immune to some [crashes](https://savannah.gnu.org/bugs/?54513), and hopefully it is more stable than TeXmacs 1.99.7 [running on OpenSuse 42.3](./Running-TeXmacs-in-OpenSuse-42.3-on-top-of-any-Linux-distro).

Install Nix and make sure that the following line is present in your `~/.bashrc`:

`if [ -e $HOME/.nix-profile/etc/profile.d/nix.sh ]; then . $HOME/.nix-profile/etc/profile.d/nix.sh; fi # added by Nix installer`

In order to have a fully functioning TeXmacs do the following:

1. `nix-env -i TeXmacs`

2. `nix-env -i glibc-locales`

3. Add this line to your `~/.bashrc`:

`export LOCALE_ARCHIVE="$(nix-env --installed --no-name --out-path --query glibc-locales)/lib/locale/locale-archive"`