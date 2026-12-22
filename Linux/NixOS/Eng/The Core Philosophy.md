# Here is what you need to know before installing NixOS:

## 1. NixOS is completely defined by a configuration file: package installation, system setup, and everything else — ALL of it lives in the config.

## 2. Migrating your system is easy! If your system breaks, you can just drop your config onto a fresh installation, and you will get the exact same setup. I recommend backing up your configs on GitHub (or wherever is convenient for you). For anyone interested, here are my [dotfiles](https://github.com/MBKCHEL/dotfiles) (my daily driver is Arch, so it's just my configs stored there :) )

## 3. NixOS supports rollbacks! When you run `sudo nixos-rebuild switch`, the system doesn't overwrite itself. Instead, it builds a new version alongside the old one, keeping the previous state intact. This is called a `generation`. If something ever breaks (hopefully, that won't happen to you :) ), you can easily roll back right from the bootloader.