# Installing packages on NixOS differs a lot from standard distros. Why? Because you have to manage everything via a config.

## For example, installing Git on Arch and NixOS:`
###### Arch
```bash
sudo pacman -S git
```
###### NixOS
```nix
environment.systemPackages = with pkgs; [
  git
  (callPackage /path/to/SysPrint/nix/package.nix { })
];
```
### After that, you need to run the following in your terminal:

```nix
sudo nixos-rebuild switch
```
This literally rebuilds your system.
## You can also install custom applications, provided they have proper support (like a `package.nix` file)

Example of a non-flake installation for SysPrint:
```bash
nix-env -f . -i # In the root of the cloned project
```

Installing it declaratively via your config:
```nix
environment.systemPackages = with pkgs; [
  (callPackage /path/to/SysPrint/nix/package.nix { })
];
```