- follow [these instructions](https://forum.openwrt.org/viewtopic.php?id=53014)
- upgrade using the latest tm02 OpenWrt sysupgrade image from [here](https://downloads.openwrt.org/chaos_calmer/15.05.1/ramips/rt305x/)
- use the LUCI web interface configure network:
  - hostname
  - WiFi SSID, security, etc.
  - static IP address
- configure WAN:
  - remove eth0 from bridge
  - add interface named wan mapped to eth0
- we should now be able to install packages:

      $ opkg update
      $ opkg install kmod-usb-storage kmod-fs-vfat block-mount kmod-nls-cp437 kmod-nls-iso8859-1 luci-app-samba luci-app-minidlna

  now we should see /dev/sd* when a USB drive is inserted