# Instructions

- Follow [these instructions](https://forum.openwrt.org/viewtopic.php?id=53014) - [this image](https://github.com/wingspinner/HooToo-Tripmate-HT-TM02-OpenWRT/blob/master/ramips_openwrt/openwrt-ramips-rt305x-ht-tm02-squashfs-factory-r44945-ws.bin) seems to work well.
- Upgrade via LUCI web interface to [this 15.05.1 image](https://downloads.openwrt.org/chaos_calmer/15.05.1/ramips/rt305x/openwrt-15.05.1-ramips-rt305x-ht-tm02-squashfs-sysupgrade.bin).
- Remove unneeded ppp packages (this is a writable install):

      $ opkg remove *ppp*

- Use the LUCI web interface configure network:
  - hostname
  - WiFi SSID, security, etc.
  - static IP address other than 192.168.1.1
- Edit LAN interface:
  - remove eth0 from lan bridge
  - *do not uncheck bridge itself*
- Create WAN interface:
  - map to eth0
  - DHCP client
- We should now be able to install packages:

      $ opkg update
      $ opkg install kmod-usb2 kmod-usb-storage kmod-fs-vfat block-mount kmod-nls-cp437 kmod-nls-iso8859-1 nano luci-app-samba luci-app-minidlna

- Now we can set up storage following [these instructions](https://wiki.openwrt.org/doc/uci/fstab) with this `/etc/config/fstab`:

      config 'global'
      	option	anon_swap	'0'
      	option	anon_mount	'1'
      	option	auto_swap	'0'
      	option	auto_mount	'1'
      	option	delay_root	'5'
      	option	check_fs	'0'

  and these steps

      $ /etc/init.d/fstab enable
      $ /etc/init.d/fstab start

- Finally, we can set up Samba and MiniDLNA to use the auto-mounted USB drive. 
These are automatically discoverable via mDNS.

# Notes

- Key differences from stock firmware:
  - configurable/extensible
  - can ssh into the device
  - open-source

- Gargoyle works but there won't be enough space to install any interesting plugins. 
- LEDE does not work (not enough RAM or flash).
- If necessary, [use TFTP in failsafe mode](https://github.com/wingspinner/HooToo-Tripmate-HT-TM02-OpenWRT/issues/13).

# TODO

- HTTP server that can coexist with LUCI - might not be necessary for documents because we have Samba
- other services - difficult on this platform with only 600kB of flash left - consider removing LUCI to free up space
- consider using the OpenWrt build system to put together an ExPod image
