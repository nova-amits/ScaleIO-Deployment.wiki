STEPS :::

Run save_fdisk.sh script on the node or save the output of `fdisk -l` on the node (SVM)
Run 'add_vd.sh' script on ESX host to add the SSD as a Virtual Drive (VD) wait for few minutes for scanning to complete , :LOCATION : : /vmfs/volumes/USCA-PROD-SSD-01 (do the LUN mapping in advance)
make a note of the NAA number and add this SSD as a RDM to SVM (from Vcenter on each SVM)
Right Click on SVM – > edit settings – > select RDM – > select the disk → add – > close
Run comp_fdisk.sh script (on SVM ) or save the `fdisk -l` output on the node and compare the difference, the newly added drive will be at /dev/sdy (if not then stop)*
Put Protection Domain in "Inactive" mode for new installation for the existing Cluster put newly deployed node in Maintenance mode. (from ScaleIO Cluster GUI or CLI)
Stop the SDS services on the node by running the following EMC scripts : /opt/emc/scaleio/sds/bin/delete_service.sh (on each SVM)
Copy the DAS software and install it by running with scaleio option :/SanDiskDASCacheInstaller-1.4.7.94-20170213-SLES-all.run -- --sio (on SVM)
make sure the DAS software is installed with SIO option by running the following command : `fscli --get-param | grep AlwaysBypassOffsetKb` and out put should look like this : (on each SVM)
make sure the cluster is healthy and there is no error or any rebalance in progress (on each SVM)
Run add_das.sh script on the node, this script will do the following  ( on SVM )
        it will add the HDD to the DAS config 
        Start the SDS services which were stopped in the step 6
        create 18 cache slots using newly added SSD
        map/assign the cache slots to HDD drives



ScaleIO-10-176-72-49:~/working # sh save_fdisk.sh



[root@nrusca-csp1041:] cd /vmfs/volumes/USCA-PROD-SSD-01
[root@nrusca-csp1041:/vmfs/volumes/5a0f0807-3969e38f-97ab-246e96693650] sh add_vd.sh
Adding drive at 32:0 to VD ...
Controller = 0
Status = Success
Description = Add VD Succeeded

23/23 RAID0 Optl  RW     Yes     NRWTD -   OFF 744.625 GB
Setting name for the added SSD for DAS ...
Controller = 0
Status = Success
Description = None

Detailed Status :
===============

------------------------------------------------
VD Property Value          Status  ErrCd ErrMsg
------------------------------------------------
23 Name     ScIO_Cache_SSD Success     0 -
------------------------------------------------


23/23 RAID0 Optl  RW     Yes     NRWTD -   OFF 744.625 GB ScIO_Cache_SSD
Starting scan on the ESX host for the newly added VD ....
Getting the NAA name for the newly added disk on ESX ....
   Device Display Name: Local DELL Disk (naa.61866da0baea950021aeef5c0bc9570c)
   
   
ScaleIO-10-176-72-60:~/working # sh comp_fdisk.sh
Newly added SD is .. : /dev/sdy 799.5
The following is the NAA ID for the newly added disk sdy: wwn-0x61866da0baebac0021aef6eb7ac652fc

inactivate PD :: 

ScaleIO-10-176-72-47:~/working # /opt/emc/scaleio/sds/bin/delete_service.sh
ScaleIO-10-176-72-47:~/working #


ScaleIO-10-176-72-60:~/working # /tmp/SanDiskDASCacheInstaller-1.4.7.94-20170213-SLES-all.run -- --sio
Verifying archive integrity... All good.
Uncompressing The installer for SanDiskDASCache SE for Linux...................................................................
Checking whether kernel 3.0.101_0.46_default is supported....
kernel 3.0.101_0.46_default is supported...
COMMERCIAL END USER LICENSE AGREEMENT
....
....
Do you accept the license agreement?(y or n)y
Preparing...                ########################################### [100%]
   1:fiop                   ########################################### [100%]
Updating module dependencies...done!
Configuring rc script...which: no systemctl in (/sbin:/bin:/usr/sbin:/usr/bin:/usr/X11R6/bin)
done
Starting Fio devices: Waiting for Ctrl device...
Control device online: (type YES to skip) >  Ok
Kernel module installed!
Setting new license...
ScaleIO Detected, trying alternative license
Successfully activated alternative license for ScaleIO environment
Detected ScaleIO installation; Adjusting parameters.
done
ScaleIO-10-176-72-60:~/working #



ScaleIO-10-176-72-47:~/working # fscli -l
List is empty. No volumes under SanDisk DAS Cache control.
ScaleIO-10-176-72-47:~/working #



ScaleIO-10-176-72-47:~/working # sh add_das.sh
Collecting SCSI devices for respective HDD ...
 Adding HDD to DAS Cache Configuration ....
ORG_PATH = /dev/sdc
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f74f8b39522
ORG_PATH = /dev/sdd
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f80f95d6137
ORG_PATH = /dev/sde
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7bf9186c13
ORG_PATH = /dev/sdf
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7cf92763a7
ORG_PATH = /dev/sdg
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f77f8de78ac
ORG_PATH = /dev/sdh
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f74f8a618ee
ORG_PATH = /dev/sdi
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f84f99cd425
ORG_PATH = /dev/sdk
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f75f8c2effe
ORG_PATH = /dev/sdl
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f85f9ad4982
ORG_PATH = /dev/sdm
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f78f8ec98c1
ORG_PATH = /dev/sdn
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7df9379a96
ORG_PATH = /dev/sdo
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f79f8faed74
ORG_PATH = /dev/sdp
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7af909c5b4
ORG_PATH = /dev/sds
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f76f8d094b2
ORG_PATH = /dev/sdt
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7ef94712ff
ORG_PATH = /dev/sdv
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f81f96cf5f2
ORG_PATH = /dev/sdw
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f83f98cda03
ORG_PATH = /dev/sdx
Filter successfully added for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f82f97cfa87
Starting SDS services on SVM ScaleIO-10-176-72-47 ....
Create Service ===> added the sds-2.0.13000.211-wrapper process to /etc/inittab

 Creating Cache using SSD ...
Ready to add cache.
Total devices    : 1
Cache mode       : WB
LSSD tag will be 0xaf22a508c2ac
Created ssd group 0000af22a508c2ad
ORG_PATH = /dev/sdy
Cache has been successfully added.
Creating SSD cache...
SSD has been formatted.
Please wait for SSD calibration to complete...
Default driver's IO-gate parameters will be used.
All cache have been added and formatted.
Collecting list of cache tags and saving it in a file 'cache-tag.txt'
Creating a map  file for cache and HDD device names ....
maping cache tag to HDD drives....
ORG_PATH = /dev/sdc
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f74f8b39522
ORG_PATH = /dev/sdd
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f80f95d6137
ORG_PATH = /dev/sde
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7bf9186c13
ORG_PATH = /dev/sdf
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7cf92763a7
ORG_PATH = /dev/sdg
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f77f8de78ac
ORG_PATH = /dev/sdh
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f74f8a618ee
ORG_PATH = /dev/sdi
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f84f99cd425
ORG_PATH = /dev/sdk
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f75f8c2effe
ORG_PATH = /dev/sdl
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f85f9ad4982
fscli -
ORG_PATH = /dev/sdm
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f78f8ec98c1
ORG_PATH = /dev/sdn
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7df9379a96
ORG_PATH = /dev/sdo
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f79f8faed74
ORG_PATH = /dev/sdp
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7af909c5b4
ORG_PATH = /dev/sds
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f76f8d094b2
ORG_PATH = /dev/sdt
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f7ef94712ff
ORG_PATH = /dev/sdv
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f81f96cf5f2
ORG_PATH = /dev/sdw
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f83f98cda03
ORG_PATH = /dev/sdx
Acceleration succeeded for /dev/disk/by-id/scsi-361866da0b8fe1c0021aa9f82f97cfa87
ScaleIO-10-176-72-47:~/working #

ScaleIO-10-176-72-47:~/working # fscli -l |egrep "Cache|dev_name|ACCELERATED"
     dev_name    = /dev/fio-0:/dev/sdc
     Cache tag   = 0xaf22a508c2ad
     **** ACCELERATED: WRITE BACK [0x00000004] ****
     dev_name    = /dev/fio-1:/dev/sdd
     Cache tag   = 0xaf22a508c2ae
     **** ACCELERATED: WRITE BACK [0x00000004] ****
     dev_name    = /dev/fio-2:/dev/sde
     Cache tag   = 0xaf22a508c2af
     **** ACCELERATED: WRITE BACK [0x00000004] ****
     dev_name    = /dev/fio-3:/dev/sdf
     Cache tag   = 0xaf22a508c2b0
     **** ACCELERATED: WRITE BACK [0x00000004] ****
     dev_name    = /dev/fio-4:/dev/sdg
     Cache tag   = 0xaf22a508c2b1
     **** ACCELERATED: WRITE BACK [0x00000004] ****
     
     ....
     ....
     
     

