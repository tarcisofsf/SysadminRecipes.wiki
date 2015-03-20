Welcome to the SysAdminRecipes wiki!


***

Extend /root ( LVM + XFS )

#umount /home
#lvremove /dev/centos/home
#lvresize /dev/centos/root -L+19050
#xfs_growfs /dev/centos/root -D 351459

links for cinder 
https://raymii.org/s/articles/Fix_inconsistent_Openstack_volumes_and_instances_from_Cinder_and_Nova_via_the_database.html