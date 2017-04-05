- follow [these instructions](https://forum.openwrt.org/viewtopic.php?id=53014)
- [this image](https://github.com/wingspinner/HooToo-Tripmate-HT-TM02-OpenWRT/blob/master/ramips_openwrt/openwrt-ramips-rt305x-ht-tm02-squashfs-factory-r44945-ws.bin) seems to work well
- upgrade via LUCI web interface to [this 15.05.1 image](https://downloads.openwrt.org/chaos_calmer/15.05.1/ramips/rt305x/openwrt-15.05.1-ramips-rt305x-ht-tm02-squashfs-sysupgrade.bin)
- remove unneeded ppp packages (this is a writable install)
- use the LUCI web interface configure network:
  - hostname
  - WiFi SSID, security, etc.
  - static IP address other than 192.168.1.1
- edit LAN interface
  - remove eth0 from lan bridge
  - *do not uncheck bridge itself*
- create WAN interface
  - map to eth0
  - DHCP client
- we should now be able to install packages:

      $ opkg update
      $ opkg install kmod-usb2 kmod-usb-storage kmod-fs-vfat block-mount kmod-nls-cp437 kmod-nls-iso8859-1 luci-app-samba luci-app-minidlna

  now we should see /dev/sd* when a USB drive is inserted