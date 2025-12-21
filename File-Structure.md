# NIX
This contains configuration files like\
`custom.nix`\
`custom-home.nix`\
`env.nix`\
`options.nix`\
`hardware.nix`\
Also flake files like\
`flake.nix`\
`flake.lock`\
As well as Importing files for better structuring like\
`System.nix`\
`Home.nix`
## Home
This contains Home-Manager config files\
`Activations.nix` Home-Manager Activations\
`External.nix` dotfiles that arent in `nix` format that are moved to the proper places\
`Hyprland.nix` The Window Manager Settings\
`Packages.nix` The file for `home.packages`\
`Programs.nix` Everything that starts out with `programs.` goes here\
`Systemd.nix` User-Level Systemd services\
`Theme.nix` GTK and QT theming\
`XDG.nix` Everything relateing to XDG protocalls

## System
`Boot.nix` The boot configuration\
`Font.nix` System-wide font settings\
`Locale.nix` Lang settings\
`Network.nix` Network Settings\
`Packages.nix` System-wide packages\
`Programs.nix` Everything that starts out with `programs.` goes here\
`Security.nix` Polkit\
`Services.nix` Preconfiured nixos services that i enabled\
`Systemd.nix` System-level systemd services\
`User.nix` System user and groups\
`Virtualisation.nix` Docker and Qemu

# Data
External files used by Home-Manager\
`vbg` video bgs\
`bg` still bgs\
`abg` non-committed bgs can be set for use in `env.nix`\
`hyprland` scripts required for hyprland use


# Archive
Old files not in use anymore but kept around for future reimplementation/refrencing
currently repurposing this section

# Scripts
ZSH scripts used to setup the computer or for general use

# README.md
Repo readme using the markdown file format 

# .gitignore
Git ignored files/directories

# install
Bash OS install script not ZSH BECAUSE it had bugs 

