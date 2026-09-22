This page lists all the options that can be set in `programs.river-next` module:
### General
* `enable`: speaks for itself, enable/disable the module.
* `package`: which `river-next` package to use. By default will use the one from this repository.
  * Note: by default, this module assumes that River package supports enabling/disabling Xwayland and manpages. Otherwise, relevant module options will have no effect!
* `xwayland.enable`: enable/disable xwayland support in `river-next`. This both builds River with support for it, as well as enables Xwayland itself.
* `manpages.enable`: builds River with(out) its man page.
* `windowManagers`: install one or more window managers supported by `river-next`. For example, [ "rill", "rhine", "machi" ].
* `extraPackages`: list of packages to install system-wide. By default, this option includes `fuzzel` and `foot`, as those are used by default in most window managers' configs.
  * Example usage: with pkgs; [ rofi alacritty swaylock ].
* `weirConfig`: Weir sets its config via init file that also launches River, which conflicts with how inits are done in this repository. This special-case option allows users to write one themselves as below or read an init file via `builtins.readFile`. Will use the file provided upstream by default.

```nix
''
  weir &
  weirctl wait-for-socket
  weirctl set border-width 2
  ...
'';
```
* `jrwmConfig`: JrWM specifies three .c files that are applied build-time and define the WM's properties. Users can pass those as follows:
  * `bindings`: Custom bindings.c for JrWM, takes a path to a file. (default = **null**)
  * `layout`: Custom layout.c for JrWM, takes a path to a file. (default = **null**)
  * `configFile`: Custom jrwm.c for JrWM, takes a path to a file. (default = **null**)
An example configuration:
```nix
jrwmConfig = {
  bindings = ./mybindings.c;
  layout = ./mylayout.c;
  configFile = ./myjrwm.c;
};
```
* `windowManagerOverrides`: attribute-set-package overrides for individual River window managers. For example, to override `rhine`, user can do `windowManagerOverrides.rhine = myRhine`.

**Note**: if you wish to override a package provided by this repository, you will have to access those through `default.nix`. Example follow outlines how to do this using a pinning tool such as `npins`:
```nix
let
  riverNext = import sources.river-next;
  weave = pkgs.callPackage riverNext.packages.weave {};
in
{
  programs.river-next.windowManagerOverrides.weave =
    weave.override {
      # Whatever you need.
    };
}
```

### Output Configuration
Several window managers will be problematic without output configuration; this is particularly relevant for multi-monitor setups. Otherwise, windows may render not a proper scale, location, or even cause a crash of the session altogether. To prevent this, `river-next` module also includes the option to install `kanshi` and write a configuration for it. This will then be passed to River's init script, which will be run before launching a window manager.
* `kanshi.enable`: if true, install and enable the daemon. Otherwise, the init script will not include kanshi.
* `kanshi.config`: write a config file, which is passed via the '-c' flag. If left as `null`, kanshi will look for configs at default paths, such as `$HOME/.config/kanshi/config`. An example configuration that can be passed is shown below.
```
  ''
    profile "home" { 
      output "eDP-1" mode 1920x1080 position 0,0
      output "HDMI-A-1" mode 2560x1440 position 1920,0
    }
  '';
```

### Input Configuration
While some window managers provide built-in support for input management, others require separate software. Currently, this applies to **rhine** via `channel` and **kwm** via `kwim`. To accommodate for this, their respective session entries start those programs before launching window managers. Users then only need to place configurations where those are expected.