Welcome to the SysAdminRecipes wiki!


***

Extend /root ( LVM + XFS )

#umount /home
#lvremove /dev/centos/home
#lvresize /dev/centos/root -L+19050
#xfs_growfs /dev/centos/root -D 351459