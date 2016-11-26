# PXE-Boot
Sehr zu empfehlen ist diese Anleitung: https://help.ubuntu.com/community/DisklessUbuntuHowto

Wir haben jedoch **andere Pfade** verwendet:
* `/nfsroot` --> `/usr/lib/pxeboot/client/`
* `/tftpboot` --> `/usr/lib/tftp` oder so

## DHCP Server
Wir verwenden den Adressraum von 192.168.101.10-49