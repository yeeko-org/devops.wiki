# Comandos

Despues de ampiar desde AWS el volumne de la instancia, se tienen que ingresar algunos comandos para que se refleje en la instancia:

df no dara la informacion del volumen a expandir, importante en ello es el Filesystem name y el Type

    ubuntu@ip-172:~$ df -hT
    Filesystem      Type   Size  Used Avail Use% Mounted on
    /dev/root       ext4    20G   20G  185M 100% /

Con  lsblk podremos ver si tenemos el espacio nuevo y el nombre del volumen

    ubuntu@ip-172:~$ lsblk
    NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
    nombre0n1      259:0    0   30G  0 disk
    ├─nombre0n1p1  259:1    0 19.9G  0 part /
    ├─nombre0n1p14 259:2    0    4M  0 part
    └─nombre0n1p15 259:3    0  106M  0 part /boot/efi

growpart amplia la particion con el nuevo espacio

    sudo growpart /dev/nombre0n1 1

resize2fs expande el sistema de archivos para que ya se tenga reflejado, se tiene que poner sobre la unidad montada nombre0n1p1  259:1    0 19.9G  0 part /.

    sudo resize2fs /dev/nvme0n1p1

verificamos que este reflejado y listo.

    ubuntu@ip-172:~$ df -h
    Filesystem       Size  Used Avail Use% Mounted on
    /dev/root         29G   20G  9.9G  66% /
