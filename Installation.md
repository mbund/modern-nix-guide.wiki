NixOS is its own linux distro, using nix configuration at its core. It does not come with a graphical installer, so we must partition our drives and install everything by hand. Here I am going to sell you on why you should install it, as well as how to install it.

## State Erasure
When running a traditional operating system, you are editing some files over time in `/etc`, `/var` and everywhere else you can imagine. Just a tweak here, and a tweak there, but tweaks that you'll never remember. It develops cruft that builds up and is the root cause of "it works on my machine" syndrome.

NixOS is a unique distro, in that you define the **entire** operating system in one file. Then, the entire operating system is built from that specification and is otherwise entirely readonly (changes must be done through nix configuration).

But with state erasure we turn it up 11, literally erasing the entire `/` on every boot. This ensures that there is no extraneous file somewhere in `/usr` or `/etc` or whatever that was edited at some point. It enforces our NixOS configuration file as the absolute and complete authority over the whole system. All state should be **opt-in state**, specifically chosen state that we persist throughout our boots, so that we are 100% confident we know every piece of configuration necessary for our system.

**In my opinion, state erasure and opt-in state is the single most compelling reason to switch to NixOS.**

### But How?
NixOS only absolutely requires `/nix` and `/boot` in order to boot up, so we persist those and can delete everything else. This section is at the top of *Installation* because erasure and opt-in state only works on certain filesystems, which we'll have to select soon. More information about the nitty-gritty will come later.

## Installation media
You can [download the official ISO here](https://nixos.org/download.html#nixos-iso), and if you do, I would highly advise that you use a graphical image. Remember that it is a live iso, so no matter what desktop environment you choose (or lack of), it will ultimately be overridden by your configuration.

However, the official iso has a couple of problems:
- It is not updated often, so the Linux kernel can be out of date, sometimes causing bad compatibility in new devices
- Flakes are not enabled by default in them, making it *just a little bit* more cumbersome for a new user following this guide

It is primarily for these two reasons that [I have created an installer ISO that I recommend you to use](https://github.com/mbund/nixos-config/releases/tag/installer-iso-latest).

## Beginning the installation
I would ***highly*** recommend that you
1. backup your data, and
2. try it in a VM first, especially if it is your first time partitioning by hand

So with that, boot into the installer media and open up a terminal (Konsole).