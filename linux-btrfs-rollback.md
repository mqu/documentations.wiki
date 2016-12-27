informations concernant l'utilisation de snapshot BTRFS sur la partition racine, ce qui permet un rollback suite à une mise a jour désastreuse.

links :
 - https://gist.github.com/wesbarnett/bcbd6217ee08c7d3581f68258a25413a
 - https://github.com/Antynea/grub-btrfs
 - http://www.funtoo.org/BTRFS_Fun#Using_snapshots_for_system_recovery_.28aka_Back_to_the_Future.29


    links :
     - https://gist.github.com/wesbarnett/bcbd6217ee08c7d3581f68258a25413a
     - https://github.com/Antynea/grub-btrfs
     - http://www.funtoo.org/BTRFS_Fun#Using_snapshots_for_system_recovery_.28aka_Back_to_the_Future.29
    
    
    marc@ubuntu:~$ sudo bash
    [sudo] Mot de passe de marc : 
    root@ubuntu:~# 
    root@ubuntu:~# 
    root@ubuntu:~# cd /root
    root@ubuntu:/root# ls
    root@ubuntu:/root# touch before-snapshot
    root@ubuntu:/root# 
    root@ubuntu:/root# mkdir /.snapshots
    root@ubuntu:/root# 
    root@ubuntu:/root# btrfs sub list /
    ID 257 gen 43 top level 5 path @
    root@ubuntu:/root# mkdir /.snapshots
    root@ubuntu:/root# btrfs subvol snapshot / /.snapshots/01
    Create a snapshot of '/' in '/.snapshots/01'
    root@ubuntu:/root# touch after-snapshot
    root@ubuntu:/root# ls
    after-snapshot  before-snapshot
    root@ubuntu:/root# ls -al /root/*snap* /.snapshots/01/root/*snap*
    -rw-r--r-- 1 root root 0 déc.  27 15:58 /.snapshots/01/root/before-snapshot
    root@ubuntu:/root# mount | grep btrfs
    /dev/sda5 on / type btrfs (rw,relatime,space_cache,subvolid=257,subvol=/@)
    /dev/sda7 on /home type btrfs (rw,relatime,space_cache,subvolid=257,subvol=/@home)
    root@ubuntu:/root# cat /etc/fstab 
    # /etc/fstab: static file system information.
    #
    # Use 'blkid' to print the universally unique identifier for a
    # device; this may be used with UUID= as a more robust way to name devices
    # that works even if disks are added and removed. See fstab(5).
    #
    # <file system> <mount point>   <type>  <options>       <dump>  <pass>
    # / was on /dev/sda5 during installation
    UUID=c4eedff5-784a-4cda-9da1-dd192befc889 /               btrfs   defaults,subvol=@ 0       1
    # /boot was on /dev/sda1 during installation
    UUID=d96bc337-a5a4-4512-ae53-776e6e77cfaa /boot           ext4    defaults        0       2
    # /home was on /dev/sda7 during installation
    UUID=1e204ea4-5429-4a22-a142-5a8b389aa2e3 /home           btrfs   defaults,subvol=@home 0       2
    # swap was on /dev/sda6 during installation
    UUID=e549874a-5cf2-44b0-9e4a-cdbe8cebb62e none            swap    sw              0       0
    
    # default volume
    
    root@ubuntu:/root# btrfs subvol get-default /
    ID 5 (FS_TREE)
    root@ubuntu:/root# btrfs subvol list /
    ID 257 gen 48 top level 5 path @
    ID 260 gen 46 top level 257 path .snapshots/01
    root@ubuntu:/root# btrfs subvol set-default 260 /
    root@ubuntu:/root# btrfs subvol get-default /
    ID 260 gen 46 top level 257 path .snapshots/01
    
    after reboot :
    root@ubuntu:~# cd /root
    root@ubuntu:/root# ls -al *snap* /.snapshots/01/root/*snap*
    -rw-r--r-- 1 root root 0 déc.  27 16:01 after-snapshot
    -rw-r--r-- 1 root root 0 déc.  27 15:58 before-snapshot
    -rw-r--r-- 1 root root 0 déc.  27 15:58 /.snapshots/01/root/before-snapshot
    
    
    root@ubuntu:/root# mount | grep sda
    /dev/sda5 on / type btrfs (rw,relatime,space_cache,subvolid=257,subvol=/@)
    /dev/sda1 on /boot type ext4 (rw,relatime,data=ordered)
    /dev/sda7 on /home type btrfs (rw,relatime,space_cache,subvolid=257,subvol=/@home)
    
    
    root@ubuntu:/root# cat /boot/grub/grub.cfg 
    ...
    
    menuentry 'Ubuntu' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-simple-c4eedff5-784a-4cda-9da1-dd192befc889' {
    	recordfail
    	load_video
    	...
    	linux	/vmlinuz-4.4.0-21-generic root=UUID=c4eedff5-784a-4cda-9da1-dd192befc889 ro rootflags=subvol=@  
    	initrd	/initrd.img-4.4.0-21-generic
    }
    
    
    root@ubuntu:~# mount /dev/sda5 /mnt ; ls -al /mnt/root ; umount /mnt
    total 8
    drwx------ 1 root root   60 déc.  27 15:58 .
    drwxr-xr-x 1 root root  212 déc.  27 16:01 ..
    -rw-r--r-- 1 root root 3106 oct.  22  2015 .bashrc
    -rw-r--r-- 1 root root    0 déc.  27 15:58 before-snapshot
    -rw-r--r-- 1 root root  148 août  17  2015 .profile
    
    root@ubuntu:~# btrfs sub list /
    ID 257 gen 57 top level 5 path @
    ID 260 gen 46 top level 257 path .snapshots/01
    root@ubuntu:~# btrfs sub set-default 257 /
    root@ubuntu:~# mount /dev/sda5 /mnt ; ls -al /mnt/root ; umount /mnt
    total 8
    drwx------ 1 root root   88 déc.  27 16:01 .
    drwxr-xr-x 1 root root  212 déc.  27 16:01 ..
    -rw-r--r-- 1 root root    0 déc.  27 16:01 after-snapshot
    -rw-r--r-- 1 root root 3106 oct.  22  2015 .bashrc
    -rw-r--r-- 1 root root    0 déc.  27 15:58 before-snapshot
    -rw-r--r-- 1 root root  148 août  17  2015 .profile
    root@ubuntu:~# btrfs sub set-default 260 /
    
    
    root@ubuntu:~# grub-install --boot-directory /.snapshots/01/boot /dev/sda
    Installation pour la plate-forme i386-pc
    Installation terminée, sans erreur.
    root@ubuntu:~# grub-mk
    grub-mkconfig         grub-mkfont           grub-mklayout         grub-mkpasswd-pbkdf2  grub-mkrescue         
    grub-mkdevicemap      grub-mkimage          grub-mknetdir         grub-mkrelpath        grub-mkstandalone     
    root@ubuntu:~# grub-mkconfig -o /.snapshots/01/
    bin/        dev/        home/       lib/        media/      opt/        root/       sbin/       snapshots/  srv/        tmp/        var/        
    boot/       etc/        initrd.img  lib64/      mnt/        proc/       run/        snap/       .snapshots/ sys/        usr/        vmlinuz     
    root@ubuntu:~# grub-mkconfig -o /.snapshots/01/boot/grub/
    fonts/   grubenv  i386-pc/ locale/  
    root@ubuntu:~# grub-mkconfig -o /.snapshots/01/boot/grub/grub.cfg
    Création du fichier de configuration GRUB…
    Image Linux trouvée : /boot/vmlinuz-4.4.0-21-generic
    Image mémoire initiale trouvée : /boot/initrd.img-4.4.0-21-generic
    fait
    
    root@ubuntu:/root# mount | grep btrfs
    /dev/sda5 on / type btrfs (rw,relatime,space_cache,subvolid=260,subvol=/@/.snapshots/01)
    /dev/sda7 on /home type btrfs (rw,relatime,space_cache,subvolid=257,subvol=/@home)
    
    root@ubuntu:/root# grub-install /dev/sda
    Installation pour la plate-forme i386-pc
    Installation terminée, sans erreur.
    
    root@ubuntu:/root# grub-mkconfig -o /boot/grub/grub.cfg 
    Création du fichier de configuration GRUB…
    Image Linux trouvée : /boot/vmlinuz-4.4.0-21-generic
    Image mémoire initiale trouvée : /boot/initrd.img-4.4.0-21-generic
    fait
    
    
    cat >> /etc/grub.d/40_custom  << EOF
    menuentry 'Ubuntu - snapshots/01' --class ubuntu --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-simple-c4eedff5-784a-4cda-9da1-dd192befc889' {
            recordfail
            load_video
            gfxmode $linux_gfx_mode
            insmod gzio
            if [ x$grub_platform = xxen ]; then insmod xzio; insmod lzopio; fi
            insmod part_msdos
            insmod ext2
            set root='hd0,msdos1'
            if [ x$feature_platform_search_hint = xy ]; then
              search --no-floppy --fs-uuid --set=root --hint-bios=hd0,msdos1 --hint-efi=hd0,msdos1 --hint-baremetal=ahci0,msdos1  d96bc337-a5a4-4512-ae53-776e6e77cfaa
            else
              search --no-floppy --fs-uuid --set=root d96bc337-a5a4-4512-ae53-776e6e77cfaa
            fi
            linux   /vmlinuz-4.4.0-21-generic root=UUID=c4eedff5-784a-4cda-9da1-dd192befc889 ro rootflags=subvol=@/.snapshots/01
            initrd  /initrd.img-4.4.0-21-generic
    }
    
    EOF
    
    root@ubuntu:/root# history
        1  apt-get update
        2  apt-get install snapper
        3  cd /root
        4  touch before-snapshot
        5  mkdir /.snapshots
        6  btrfs sub list /
        7  btrfs subvol snapshot / /.snapshots/01
        8  touch after-snapshot
        9  ls -al /root/*snap* /.snapshots/01/root/*snap*
       10  btrfs subvol list /
       11  vi /boot/grub/grub.cfg 
       12  cat /boot/grub/grub.cfg 
       13  vi /etc/grub.d/40_custom 
       14  ls
       15  btrfs subvol get-default /
       16  btrfs subvol list /
       17  btrfs subvol set-default 260 /
       18  btrfs subvol get-default /
       19  grub-mkconfig -o /boot/grub/grub.cfg 
       20  less /boot/grub/grub.cfg 
       21  history
    
