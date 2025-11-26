Just like Custom.nix this file is a Home-Nixos file that is not commited to git heres another snippit of mine as an example:

```nix
{ ... }:
{
  systemd.user.services = {
    flask-notify = {
      Unit = {
        Description = "Flask Notification App";
        After = [ "graphical-session.target" ];
      };
      Service = {
        WorkingDirectory = "/home/nate/Code/notifypc";
        ExecStart = "/run/current-system/sw/bin/nix-shell --command 'python3 app.py'";
        Restart = "always";
      };
      Install = {
        WantedBy = [ "graphical-session.target" ];
      };
    };
  };

}

```