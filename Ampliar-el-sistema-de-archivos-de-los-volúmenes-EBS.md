# Comandos

Después de ampliar el volumen de la instancia desde AWS, es necesario ejecutar algunos comandos para que se refleje el cambio en la instancia:

1. **Verificar el volumen actual**:  
    Con el comando `df` podemos ver la información del volumen a expandir. Es importante fijarse en el nombre del _Filesystem_ y el _Type_.

        ubuntu@ip-172:~$ df -hT
        Filesystem      Type   Size  Used Avail Use% Mounted on
        /dev/root       ext4    20G   20G  185M 100% /

2. **Verificar el espacio disponible**:  
    Con el comando `lsblk` podemos verificar si ya contamos con el nuevo espacio y conocer el nombre del volumen.

        ubuntu@ip-172:~$ lsblk
        NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
        nvme0n1      259:0    0   30G  0 disk
        ├─nvme0n1p1  259:1    0 19.9G  0 part /
        ├─nvme0n1p14 259:2    0    4M  0 part
        └─nvme0n1p15 259:3    0  106M  0 part /boot/efi

3. **Expandir la partición**:  
    Con el comando `growpart` ampliamos la partición para incluir el nuevo espacio disponible.

        sudo growpart /dev/nvme0n1 1

4. **Expandir el sistema de archivos**:  
    Con `resize2fs` se expande el sistema de archivos para reflejar el nuevo tamaño. Debemos especificar la partición montada (`nvme0n1p1`).

        sudo resize2fs /dev/nvme0n1p1

5. **Verificar el resultado**:  
    Finalmente, verificamos que el nuevo tamaño se haya aplicado correctamente.

        ubuntu@ip-172:~$ df -h
        Filesystem       Size  Used Avail Use% Mounted on
        /dev/root         29G   20G  9.9G  66% /
