This is just a System-Nixos file that does not get commited to git so go wild! heres a snippit from mine as an example

```nix
{ pkgs, ... }:
{
  services.jellyfin.enable = true;
  services.jellyfin.openFirewall = true;
  services.jellyfin.user = "X";
  environment.systemPackages = [
    pkgs.jellyfin
    pkgs.jellyfin-web
    pkgs.jellyfin-ffmpeg
  ];
  services.tailscale.enable = true;
  networking.firewall = {
    enable = true;
    allowedTCPPorts = [
      22
      53317
      25565
      5000
      8096
    ];
  };
  services.minecraft-server = {
    enable = false;
    eula = true;
    package = pkgs.papermcServers.papermc;
    declarative = true;
    openFirewall = true;
    serverProperties = {
      server-port = 25565;
      difficulty = "normal";
      gamemode = "survival";
      max-players = 4;
      motd = "X";
      seed = "X";
      simulation-distance = 10;
      online-mode = false;
    };

  };

}

``` 