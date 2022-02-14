NixOS is its own linux distro, using nix configuration at its core. It does not come with a graphical installer, so we must partition our drives and install everything by hand. Here I am going to sell you on why you should install it, as well as how to install it.

## State Erasure
When running a traditional operating system, you are editing some files over time in `/etc`, `/var` and everywhere else you can imagine. Just a tweak here, and a tweak there, but tweaks that you'll never remember. It develops cruft that builds up and is the root cause of "it works on my machine" syndrome.

NixOS is a unique distro, in that you define the **entire** operating system in one file. Then, the entire operating system is built from that specification and is otherwise entirely readonly (changes must be done through nix configuration).

But with state erasure we turn it up 11, literally erasing the entire `/` on every boot. This ensures that there is no extraneous file somewhere in `/usr` or `/etc` or whatever that was edited at some point. It enforces our NixOS configuration file as the absolute and complete authority over the whole system. All state should be **opt-in state**, specifically chosen state that we persist throughout our boots, so that we are 100% confident we know every piece of configuration necessary for our system.

**In my opinion, state erasure and opt-in state is the single most compelling reason to switch to NixOS.**

### But How?
NixOS only absolutely requires `/nix` and `/boot` in order to boot up, so we persist those and can delete everything else. This section is at the top of *Installation* because erasure and opt-in state only works on certain filesystems, which we'll have to select soon. More information about the nitty-gritty will come later.

## Installation
NixOS does not have a graphical installer, so we must do our partitioning, etc. by hand. This isn't as scary as it sounds, if you are new to partition by hand, [you can find my in-depth guide written here](https://github.com/mbund/modern-nix-guide/wiki/Guided-Installation) that also includes some specific oddities to NixOS.

Partitioning is very specific to the hardware you have and your requirements. Here are a couple of things to keep in mind as you are doing the partitioning that is specific to NixOS:
- With NixOS it is useful to have an abnormally large `/boot` partition (I would recommend around 2GiB), because NixOS keeps around all full Linux kernels until we explicitly say we want to delete them. They're each around 30MiB, and if you're running on the latest kernel they add up really quickly and will limit the amount of configurations you have to roll back to. Learn more about [garbage collection]().
- State erasure relies on rollbacks provided by the filesystem, so your root `/` partition should be something like `btrfs`, `zfs`, or even `tmpfs` (although not recommended)
- NixOS has a rather unqiue bootloader that lets you choose configurations to roll back to, so it is easiest to let NixOS handle your bootloader if you have multiple operating systems installed (or to chainload to it, but still let it manage its own `/boot` partition)
- I recommend my custom installation ISO instead of the official one for [reasons listed at the beginning of my guided installation](https://github.com/mbund/modern-nix-guide/wiki/Guided-Installation)

## Full Example
For beginners, modifying/using one of these scripts will probably be the best option for you.