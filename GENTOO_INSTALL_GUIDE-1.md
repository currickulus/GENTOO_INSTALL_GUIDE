# Gentoo Linux Installation Guide
## Hardware: Ryzen 5500X3D, B550, RTX 3080 Ti, 96GB RAM
### Target: Sway/Wayland, NVIDIA Official, Google Chrome, Neovim, PipeWire/Bluetooth, KVM/QEMU, Apache

---

## Pre-Installation

### Create Bootable USB
```bash
dd if=livegui-amd64-YYYYMMDDTHHMMSSZ.iso of=/dev/sdX bs=4M status=progress oflag=sync
```
Boot the USB in **UEFI mode** from your BIOS boot menu (select the entry that says "UEFI: [device]").

---

## Partitioning

```bash
sudo su -
gdisk /dev/nvme0n1
```

Inside gdisk:
```
o        # new GPT table
y
n        # partition 1 - EFI
1
<enter>
+1G
ef00
n        # partition 2 - root
2
<enter>
<enter>
8300
w
y
```

If kernel still has old partition table loaded:
```bash
vgchange -an
partprobe /dev/nvme0n1
```

Format:
```bash
mkfs.vfat -F32 /dev/nvme0n1p1
mkfs.ext4 /dev/nvme0n1p2
```

Mount:
```bash
mount /dev/nvme0n1p2 /mnt/gentoo
mkdir -p /mnt/gentoo/boot/efi
mount /dev/nvme0n1p1 /mnt/gentoo/boot/efi
```

---

## Stage3

Download from https://distfiles.gentoo.org/releases/amd64/autobuilds/current-stage3-amd64-systemd/

Get the exact filename first:
```bash
wget https://distfiles.gentoo.org/releases/amd64/autobuilds/current-stage3-amd64-systemd/
cat index.html | grep stage3
```

Download and extract:
```bash
cd /mnt/gentoo
wget https://distfiles.gentoo.org/releases/amd64/autobuilds/current-stage3-amd64-systemd/stage3-amd64-systemd-YYYYMMDDTHHMMSSZ.tar.xz
tar xpvf stage3-amd64-systemd-YYYYMMDDTHHMMSSZ.tar.xz --xattrs --numeric-owner
```

**Note:** Use `--xattrs` not `--xattrs-include` on the Gentoo live ISO.

---

## Chroot Setup

```bash
mkdir -p /mnt/gentoo/etc/portage/repos.conf
cp /mnt/gentoo/usr/share/portage/config/repos.conf /mnt/gentoo/etc/portage/repos.conf/gentoo.conf
cp -L /etc/resolv.conf /mnt/gentoo/etc/
mount --types proc /proc /mnt/gentoo/proc
mount --rbind /sys /mnt/gentoo/sys
mount --make-rslave /mnt/gentoo/sys
mount --rbind /dev /mnt/gentoo/dev
mount --make-rslave /mnt/gentoo/dev
mount --bind /run /mnt/gentoo/run
mount --make-slave /mnt/gentoo/run
chroot /mnt/gentoo /bin/bash
source /etc/profile
export PS1="(chroot) $PS1"
```

---

## make.conf

`/etc/portage/make.conf`:
```bash
COMMON_FLAGS="-O2 -pipe"
CFLAGS="${COMMON_FLAGS}"
CXXFLAGS="${COMMON_FLAGS}"
FCFLAGS="${COMMON_FLAGS}"
FFLAGS="${COMMON_FLAGS}"

# Add -march=znver3 after base system is bootstrapped
# COMMON_FLAGS="-march=znver3 -O2 -pipe"

MAKEOPTS="-j12"

CPU_FLAGS_X86="mmx mmxext sse sse2 sse3 sse4_1 sse4_2 avx avx2 ssse3 pclmul aes"

USE="wayland gtk X nvidia elogind -consolekit pipewire alsa bluetooth dbus policykit"

VIDEO_CARDS="nvidia"
INPUT_DEVICES="libinput"

GENTOO_MIRRORS="https://distfiles.gentoo.org"

ACCEPT_LICENSE="*"
ACCEPT_KEYWORDS="amd64"

L10N="en"
LINGUAS="en"

GRUB_PLATFORMS="efi-64"
```

---

## Portage Sync and World Update

```bash
emerge-webrsync
emerge --sync
emerge --oneshot sys-apps/portage
emerge --update --deep --newuse --autounmask-write @world
etc-update   # type -3, then y
emerge --update --deep --newuse @world
emerge --depclean
```

**Standard pattern for USE flag issues:**
```bash
emerge --autounmask-write <package>
etc-update    # -3 then y
emerge <package>
```

---

## Timezone and Locale

```bash
ln -sf /usr/share/zoneinfo/America/Los_Angeles /etc/localtime
```

`/etc/locale.gen` - add:
```
en_US.UTF-8 UTF-8
```

```bash
locale-gen
eselect locale set en_US.utf8
env-update && source /etc/profile && export PS1="(chroot) $PS1"
```

---

## Kernel

```bash
emerge sys-kernel/gentoo-sources sys-kernel/linux-firmware sys-kernel/genkernel
eselect kernel set 1
genkernel --menuconfig all
```

Key options to enable in menuconfig:
- **Virtualization** → KVM support + KVM for AMD processors (both `[*]`)
- **Device Drivers → IOMMU Hardware Support** → AMD IOMMU support `[*]`, IOMMU Userspace API `<*>`

After menuconfig saves, genkernel compiles automatically (~20-30 min on Ryzen).

---

## fstab

Get UUIDs:
```bash
blkid
```

`/etc/fstab`:
```
UUID=<root-uuid>     /         ext4  defaults,noatime  0 1
/dev/nvme0n1p1       /boot/efi  vfat  defaults          0 2
```

**Note:** Use device path for EFI if vfat UUID isn't showing in blkid.

---

## Hostname and Root Password

```bash
echo "yourhostname" > /etc/hostname
passwd
```

---

## GRUB

```bash
emerge sys-boot/grub sys-fs/dosfstools
mkfs.vfat -F32 /dev/nvme0n1p1
mount /dev/nvme0n1p1 /boot/efi
```

From **outside the chroot**, mount EFI vars:
```bash
mkdir -p /mnt/gentoo/sys/firmware/efi/efivars
mount --bind /sys/firmware/efi/efivars /mnt/gentoo/sys/firmware/efi/efivars
```

Back in chroot:
```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --removable
grub-mkconfig -o /boot/grub/grub.cfg
```

**Note:** Use `--removable` flag if EFI vars aren't accessible from chroot (common when live ISO boots in legacy mode).

---

## User Creation

```bash
useradd -m -G wheel,audio,video,usb,kvm -s /bin/bash youruser
passwd youruser
echo "youruser ALL=(ALL) ALL" >> /etc/sudoers
```

---

## First Boot

Exit chroot and reboot:
```bash
exit
umount -R -l /mnt/gentoo
reboot
```

Select your drive from BIOS boot menu.

### Fix boot-efi.mount failure

If `systemctl --failed` shows `boot-efi.mount` failed, the EFI partition needs reformatting. Boot back into live ISO, chroot in, and:

```bash
emerge sys-fs/dosfstools
umount /boot/efi
mkfs.vfat -F32 /dev/nvme0n1p1
mount /dev/nvme0n1p1 /boot/efi
grub-install --target=x86_64-efi --efi-directory=/boot/efi --removable
grub-mkconfig -o /boot/grub/grub.cfg
```

---

## Networking

### Static IP via NetworkManager
```bash
nmcli connection modify "Wired connection 1" \
  ipv4.addresses 192.168.0.48/24 \
  ipv4.gateway 192.168.0.1 \
  ipv4.dns "8.8.8.8 1.1.1.1" \
  ipv4.method manual
nmcli connection down "Wired connection 1"
nmcli connection up "Wired connection 1"
```

### WiFi (RTL8851BE - requires out-of-tree driver)
The Realtek RTL8851BE WiFi card is not supported by the mainline kernel. Use ethernet during initial setup.

---

## Essential Packages

```bash
emerge app-admin/sudo
emerge net-misc/networkmanager net-misc/dhcpcd sys-fs/dosfstools
emerge sys-kernel/genkernel
emerge app-portage/gentoolkit
emerge dev-vcs/git
emerge app-editors/neovim
emerge gui-wm/sway gui-apps/foot gui-apps/mako gui-apps/grim gui-apps/slurp
emerge www-client/google-chrome   # requires gentoo-zh overlay
emerge www-servers/apache
emerge net-dns/ddclient
emerge app-crypt/certbot app-crypt/certbot-apache
emerge net-wireless/bluez
emerge media-video/pipewire media-video/wireplumber
emerge media-sound/pulseaudio-daemon
emerge app-emulation/libvirt app-emulation/qemu
emerge dev-lang/python dev-lang/nodejs
emerge media-gfx/blender   # long compile, needs CPU_FLAGS_X86 set
```

---

## NVIDIA Drivers

```bash
emerge x11-drivers/nvidia-drivers
```

Blacklist nouveau:
```bash
echo "blacklist nouveau" >> /etc/modprobe.d/blacklist.conf
echo "options nouveau modeset=0" >> /etc/modprobe.d/blacklist.conf
```

Load NVIDIA modules:
```bash
modprobe nvidia
modprobe nvidia_modeset
modprobe nvidia_uvm
modprobe nvidia_drm
```

Persist across reboots - add to `/etc/modules-load.d/nvidia.conf`:
```
nvidia
nvidia_modeset
nvidia_uvm
nvidia_drm
```

---

## Google Chrome (Binary)

```bash
emerge app-eselect/eselect-repository
eselect repository enable gentoo-zh
emerge --sync gentoo-zh
emerge www-client/google-chrome
```

---

## Sway Configuration

`~/.config/sway/config` - add at the top:
```
exec systemctl --user import-environment DISPLAY WAYLAND_DISPLAY SWAYSOCK XDG_CURRENT_DESKTOP
exec dbus-update-activation-environment --systemd DISPLAY WAYLAND_DISPLAY SWAYSOCK XDG_CURRENT_DESKTOP
```

Start Sway with dbus session:
```bash
dbus-run-session sway
```

Or add to shell profile for automatic start on login.

---

## PipeWire / PulseAudio / Bluetooth Audio

### USE flags
```bash
echo "media-video/pipewire bluetooth -sound-server" > /etc/portage/package.use/pipewire
emerge --newuse media-video/pipewire
emerge media-sound/pulseaudio-daemon
```

### Enable services
```bash
systemctl --user enable pulseaudio.service pulseaudio.socket
systemctl enable bluetooth
```

### Fix systemd user session permissions
```bash
sudo chown -R youruser:youruser /home/youruser/.config/systemd
sudo loginctl enable-linger youruser
sudo systemctl start user@1000.service
```

### Bluetooth audio startup sequence
PipeWire and PulseAudio conflict over bluetooth UUID registration. The correct startup order:

```bash
systemctl --user stop pipewire.socket pipewire-pulse.socket pipewire wireplumber
systemctl --user restart pulseaudio
bluetoothctl connect XX:XX:XX:XX:XX:XX
```

Add to Sway config for automatic startup:
```
exec systemctl --user stop pipewire.socket pipewire-pulse.socket pipewire wireplumber && systemctl --user restart pulseaudio && sleep 3 && bluetoothctl connect XX:XX:XX:XX:XX:XX
```

### Pair bluetooth device
```bash
bluetoothctl
power on
scan on
pair XX:XX:XX:XX:XX:XX
trust XX:XX:XX:XX:XX:XX
connect XX:XX:XX:XX:XX:XX
```

---

## Apache Web Server

```bash
emerge www-servers/apache
systemctl enable apache2
systemctl start apache2
```

Edit `/etc/apache2/vhosts.d/default_vhost.include`:
```apache
DocumentRoot "/var/www/html"
<Directory "/var/www/html">
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

---

## SSL Certificates (Let's Encrypt)

```bash
emerge app-crypt/certbot app-crypt/certbot-apache
certbot --apache -d yourdomain.com
```

Turn off Cloudflare proxy (gray cloud) temporarily for domain verification, then re-enable after cert is issued.

---

## ddclient (Cloudflare Dynamic DNS)

```bash
emerge net-dns/ddclient
```

`/etc/ddclient/ddclient.conf`:
```
daemon=300
syslog=yes
ssl=yes
protocol=cloudflare
use=web, web=checkip.amazonaws.com
login=token
password=YOUR_CLOUDFLARE_API_TOKEN
zone=yourdomain.com
yourdomain.com
```

```bash
systemctl enable ddclient
systemctl start ddclient
```

---

## KVM/QEMU Virtual Machines

```bash
emerge app-emulation/libvirt app-emulation/qemu
systemctl enable libvirtd
systemctl start libvirtd
```

Default VM image location: `/var/lib/libvirt/images/`

---

## Known Issues and Workarounds

### GCC 15 / LTO build failures
Some packages fail with `lto-guarantee-fat` errors. Create a package-specific env:
```bash
echo 'CFLAGS="-O1 -pipe"' > /etc/portage/env/no-opts
echo 'CXXFLAGS="-O1 -pipe"' >> /etc/portage/env/no-opts
echo "<package-name> no-opts" >> /etc/portage/package.env/<name>
```

### binutils-libs slot conflict
If `binutils-libs-2.46.0` fails, mask it:
```bash
echo "=sys-libs/binutils-libs-2.46.0" >> /etc/portage/package.mask/binutils
```

### EFI variables not accessible from chroot
Use `--removable` flag with grub-install. This writes to the fallback EFI path which works without EFI var access.

### PipeWire bluetooth UUID conflict with PulseAudio
PipeWire registers bluetooth audio profiles before PulseAudio can. Stop PipeWire sockets before starting PulseAudio for bluetooth audio to work.

### RTL8851BE WiFi not supported
The B550 Eagle WiFi6 onboard RTL8851BE chip requires an out-of-tree driver not available in mainline kernel 6.18. Use ethernet during setup.

---

## Useful Commands

```bash
# Update world
emerge --update --deep --newuse @world

# Clean old packages  
emerge --depclean

# Search packages
emerge --search <name>

# Check USE flags
equery uses <package>

# Find what owns a file
equery belongs /path/to/file

# Rebuild package
emerge --oneshot <package>

# Check failed services
systemctl --failed
journalctl -u <service> -n 50
```

---

*Built April 12-13, 2026 on Albatross (Ryzen 5500X3D)*
