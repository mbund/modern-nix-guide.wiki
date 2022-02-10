NixOS is its own linux distro, using nix configuration at its core. It does not come with a graphical installer, so we must partition our drives and install everything by hand. Here I am going to sell you on why you should install it, as well as how to install it.

## State Erasure
When running a traditional operating system, you are editing some files over time in `/etc`, `/var` and everywhere else you can imagine. Just a tweak here, and a tweak there, but tweaks that you'll never remember. It develops cruft that builds up and is the root cause of "it works on my machine" syndrome.

NixOS is a unique distro, in that you define the **entire** operating system in one file. Then, the entire operating system is built from that specification and is otherwise entirely readonly (changes must be done through nix configuration).

But with state erasure we turn it up 11, literally erasing the entire `/` on every boot. This ensures that there is no extraneous file somewhere in `/usr` or `/etc` or whatever that was edited at some point. It enforces our NixOS configuration file as the absolute and complete authority over the whole system. All state should be **opt-in state**, specifically chosen state that we persist throughout our boots, so that we are 100% confident we know every piece of configuration necessary for our system.

**In my opinion, state erasure and opt-in state is the single most compelling reason to switch to NixOS.**

### But How?
NixOS only absolutely requires `/nix` and `/boot` in order to boot up, so we persist those and can delete everything else. This section is at the top of *Installation* because erasure and opt-in state only works on certain filesystems, which we'll have to select soon. More information about the nitty-gritty will come later.

## Installation Steps
You can [download the official ISO here](https://nixos.org/download.html#nixos-iso), and if you do, I would highly advise that you use a graphical image. Remember that it is a live iso, so no matter what desktop environment you choose (or lack of), it will ultimately be overridden by your configuration.

However, the official iso has a couple of problems:
- It is not updated often, so the Linux kernel can be out of date, sometimes causing bad compatibility in new devices
- Flakes are not enabled by default in them, making it *just a little bit* more cumbersome for a new user following this guide

It is primarily for these two reasons that [I have created an installer ISO that I recommend you to use](https://github.com/mbund/nixos-config/releases/tag/installer-iso-latest).

Before we get started, I would ***highly*** recommend that you
1. backup your data, and
2. try it in a VM first, especially if it is your first time partitioning by hand

So with that, boot into the installer media and open up a terminal (Konsole).

> 🛈 INFO - General\
> Partitioning and installation varies greatly from system to system so no guide can ever be 100% correct for your PC. Carefully review the commands you run and maybe even keep a log of the commands you run, it will be helpful for debugging later.

> 🛈 INFO - Multiple drives\
> As we will learn, NixOS stores every program in `/nix/store` which can only be split on the filesystem level with some kind of RAID. You cannot tier some programs on one disk vs some programs on another disk if it is installed through nix, so make sure that you have enough storage properly mounted on `/nix/store`.

### Formatting
We will be reformatting our drive and adding our required boot partitions. If you are dual booting, skip this section because we will be erasing the entire drive.

> ⚠ WARNING\
> This will erase the entire drive

To continue, you must know whether you device supports UEFI or only BIOS. *In general*, devices after ~2005 should support UEFI, but it is **entirely** dependent on your motherboard, which you must research yourself. Only follow the header corresponding to your system (if you want to install with UEFI or on legacy BIOS).

> 🛈 INFO - Linux veterans\
> With NixOS it is useful to have an abnormally large `/boot` partition, because NixOS keeps around all full Linux kernels until we explicitly say we want to delete them. They're each around 30MiB, and if you're running on the latest kernel they add up really quickly and will limit the amount of configurations you have to roll back to. Learn more about [garbage collection]().

> 🛈 INFO\
> Most (all) of these commands will have to be run as root, i.e. with `sudo`.

#### UEFI/GPT
These commands will do the following:

- Erase current drive partition table and ensure it's using [GPT](https://en.wikipedia.org/wiki/GUID_Partition_Table)

- Create `/boot` partition
  - label: `BOOT`
  - size: first `2048MiB`
  - flags: none
  - filesystem: `ext4`
  - future mount point: `/boot`

- Create UEFI ESP partition
  - label: `UEFI-ESP`
  - size: next `512MiB`[^efisize]
  - flags: `boot`, `esp`
  - filesystem: `fat32`
  - future mount point: `/boot/efi`

```sh
sgdisk --zap-all /dev/nvme0n1

# /boot
sgdisk -n 0:0:+2048MiB /dev/nvme0n1
mkfs.ext4 -L BOOT /dev/nvme0n1p1

# UEFI ESP
sgdisk -n 0:0:+512MiB -t 0:ef00 /dev/nvme0n1
mkfs.vfat -F 32 -n UEFI-ESP /dev/nvme0n1p2
```

[^efisize]: see [this linux question](https://askubuntu.com/questions/1313154/how-to-know-the-proper-amount-of-needed-disk-space-for-efi-partition)

#### BIOS/GPT
If your computer is so old that it does not have a UEFI, then this is where you want to be.
These commands will do the following:

- Erase current drive partition table and ensure it's using [GPT](https://en.wikipedia.org/wiki/GUID_Partition_Table)

- Create `/boot` partition
  - label: `BOOT`
  - size: first `2048MiB`
  - flags: none
  - filesystem: `ext4`
  - future mount point: `/boot`

- Create BIOS boot partition
  - size: next `2MiB`
  - flags: `bios_grub`

```sh
sgdisk --zap-all /dev/nvme0n1

# /boot
sgdisk -n 0:0:+2048MiB /dev/nvme0n1
mkfs.ext4 -L BOOT /dev/nvme0n1p1

# BIOS boot
sgdisk -n 0:0:+512MiB -t 0:ef02 /dev/nvme0n1
```

### Root partition
Now you need to decide what you want your root partition to be. If you want to use opt-in state erasure (as described above) you need to use a filesystem that supports rollbacks. [My erasure module](https://github.com/mbund/nix-erasure) currently only supports `btrfs` for easy rollback support, and installing/using `btrfs` is the only guide available on this page right now.
> TODO: `zfs` install guide

We are going to select which partition we want to format. If you were following along with installing it by erasing the drive completely, we can allocate the rest of the root drive by doing this:
```sh
# allocate rest of drive to `/` (root)
sgdisk -n 0:0:0 /dev/nvme0n1
```
## Encryption
Now we can encrypt the partition if we want to (recommended, but you can skip this step).

## `btrfs`

## Single Boot
The following will be how to partition your boot drive from scratch.
> ⚠ WARNING\
> This will erase the entire drive

## Dual/Multi Boot
### NixOS bootloader
### Another bootloader
You will need to chainload the NixOS bootloader in GRUB.

## Complete example