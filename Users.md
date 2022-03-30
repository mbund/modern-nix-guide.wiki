## `nixos-configurator` group
When the NixOS configuration is in a "global" place, such as `/etc/nixos`, it can be annoying to edit because it is owned by `root`. Instead, consider creating a group `nixos-configurator` to add users that are allowed to edit the global configuration, so that they can use their own preferred editors, etc. Note that you will still have to rebuild as root (with `sudo`).

For example, add this to your NixOS configuration:
```
users.groups = {
  nixos-configurator = {};
};

# then add to your user's `extraGroups`
users.users.mbund.extraGroups = [ "nixos-configurator" ... ]
```

Then rebuild and run these commands:
```
sudo chown -R root:nixos-configurator /etc/nixos
find /etc/nixos -type d -exec sudo chmod 775 {} \;
find /etc/nixos -type f -exec sudo chmod 664 {} \;
```