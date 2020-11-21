In order to use XLink Kai for the Adhoc networking in Jpcsp, please follow the following steps:
1. Copy the following files from a real PSP flash0:
```
flash0/kd/ifhandle.prx
flash0/kd/memab.prx
flash0/kd/pspnet.prx
flash0/kd/pspnet_adhoc.prx
flash0/kd/pspnet_adhoc_auth.prx
flash0/kd/pspnet_adhoc_discover.prx
flash0/kd/pspnet_adhoc_download.prx
flash0/kd/pspnet_adhoc_matching.prx
flash0/kd/pspnet_adhoc_transfer_int.prx
flash0/kd/pspnet_adhocctl.prx
flash0/kd/pspnet_apctl.prx
flash0/kd/pspnet_inet.prx
flash0/kd/pspnet_resolver.prx
flash0/kd/pspnet_upnp.prx
flash0/kd/pspnet_wispr.prx
flash0/kd/utility.prx
flash0/vsh/module/*
flash0/vsh/resource/*
```
2. Install and configure the latest XLink Kai version from [https://www.teamxlink.co.uk/](https://www.teamxlink.co.uk/)
3. Start XLink Kai
4. Start Jpcsp, in the Options / Settings / Network tab, select "XLink Kai support".

Connections to a real PSP, even to a PSP Vita, is possible through XLink Kai.

Known restrictions:
* Some games are using a special Adhoc feature called GameMode (by using PSP calls to sceNetAdhocctlCreateEnterGameMode()). This feature is not yet supported, which means not all games will work properly. This is planned for a later release.