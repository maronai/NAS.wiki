Welcome to the NAS wiki!

# Recovering data

My NAS has been stopped woking. I had 2 RAID-1 Volumes, so I moved 1 disk from each volume to a PC running Ubuntu. I run `lsblk -f` which showed the followings:

sdb                                                                                               
├─sdb1 linux_raid_member 1.2   bt:3           c880c6d2-0181-d3aa-3fef-b0fff5f7a5ee                
├─sdb2 linux_raid_member 1.2   AS6204T-46D7:0 36c364b7-c2d1-24e3-f7cc-9f44cdc7614f                
├─sdb3 linux_raid_member 1.2   Sophy:126      e7fbbf52-7e74-1870-aadf-c8faba1e5bcd                
└─sdb4 linux_raid_member 1.2   Sophy:2        80801099-1c64-75b7-fd06-312f62d19a40                
sdc                                                                                               
├─sdc1                                                                                            
├─sdc2 linux_raid_member 1.2   AS6204T-46D7:0 36c364b7-c2d1-24e3-f7cc-9f44cdc7614f                
├─sdc3 linux_raid_member 1.2   Sophy:126      e7fbbf52-7e74-1870-aadf-c8faba1e5bcd                
└─sdc4 linux_raid_member 1.2   AS6204T-46D7:1 7b9a0243-dfca-39e1-8a45-f5657686734e                

Mounting sdb4 and sdc4 was failing, it said it cannot mount linux_raid_member filesystem type. I found this [Linuxquestions](https://www.linuxquestions.org/questions/linux-newbie-8/problems-mounting-partition-from-a-linux-raid-array-raid-1-using-mdadm-4175632478/page2.html) thread and tried fixing it. 

I unstalled mdadm `apt install mdadm`

I run `mdadm --assemble --scan` and after that `lsblk -f` looked differently:

sdb                                                                                                  
├─sdb1    linux_raid_member 1.2   bt:3           c880c6d2-0181-d3aa-3fef-b0fff5f7a5ee                
├─sdb2    linux_raid_member 1.2   AS6204T-46D7:0 36c364b7-c2d1-24e3-f7cc-9f44cdc7614f                
│ └─md0   ext4              1.0                  44713e1c-d348-4c5f-a1fc-667f151b0ed6                
├─sdb3    linux_raid_member 1.2   Sophy:126      e7fbbf52-7e74-1870-aadf-c8faba1e5bcd                
│ └─md126 swap              1                    faf239ca-f8f0-4545-af87-6242eaab4298                
└─sdb4    linux_raid_member 1.2   Sophy:2        80801099-1c64-75b7-fd06-312f62d19a40                
  └─md2   ext4              1.0                  9fe031f7-b465-475e-98aa-d7da45951405                
sdc                                                                                                  
├─sdc1                                                                                               
├─sdc2    linux_raid_member 1.2   AS6204T-46D7:0 36c364b7-c2d1-24e3-f7cc-9f44cdc7614f                
│ └─md0   ext4              1.0                  44713e1c-d348-4c5f-a1fc-667f151b0ed6                
├─sdc3    linux_raid_member 1.2   Sophy:126      e7fbbf52-7e74-1870-aadf-c8faba1e5bcd                
│ └─md126 swap              1                    faf239ca-f8f0-4545-af87-6242eaab4298                
└─sdc4    linux_raid_member 1.2   AS6204T-46D7:1 7b9a0243-dfca-39e1-8a45-f5657686734e                
  └─md1   ext4              1.0                  6f489b4d-e119-42b4-8c3e-13c3f25c0556                

After that I added all the discs to my linux machine. mdadm did his magic and started all RAIDs at boot. The problem I faced was that the volumes were degraded.

`cat / proc/mdstat`

> Personalities : [raid1] [raid0] [raid6] [raid5] [raid4] [raid10] 
>
> md2 : active raid1 sda4[1]
>       5855934464 blocks super 1.2 [2/1] [_U]
>       
> md126 : active raid1 sdf3[0] sdb3[4] sda3[5] sde3[6]
>       2095104 blocks super 1.2 [4/4] [UUUU]
>       
> md0 : active raid1 sdf2[0] sda2[5]
>       2095104 blocks super 1.2 [4/2] [U__U]
>       
> md1 : active raid1 sdf4[0]
>       7809438720 blocks super 1.2 [2/1] [U_]
>       
> unused devices: <none>

`mdadm -D /dev/md2`

> /dev/md2:
>            Version : 1.2
>      Creation Time : Mon Aug 31 21:30:06 2020
>         Raid Level : raid1
>         Array Size : 5855934464 (5.45 TiB 6.00 TB)
>      Used Dev Size : 5855934464 (5.45 TiB 6.00 TB)
>       Raid Devices : 2
>      Total Devices : 1
>        Persistence : Superblock is persistent

>        Update Time : Sun Sep  1 05:38:22 2024
>              State : clean, degraded 
>     Active Devices : 1
>    Working Devices : 1
>     Failed Devices : 0
>      Spare Devices : 0

> Consistency Policy : resync

>               Name : Sophy:2
>               UUID : 80801099:1c6475b7:fd06312f:62d19a40
>             Events : 493

>     Number   Major   Minor   RaidDevice State
>        -       0        0        0      removed
>        1       8        4        1      active sync   /dev/sda4

# Rebuilding RAID

`mdadm --stop /dev/md2`

mdadm: stopped /dev/md2

`mdadm --assemble --scan`

> mdadm: /dev/md/2 has been started with 1 drive (out of 2).

> mdadm: Found some drive for an array that is already active: /dev/md/0

> mdadm: giving up.

> mdadm: Found some drive for an array that is already active: /dev/md/1

> mdadm: giving up.

> mdadm: Found some drive for an array that is already active: /dev/md/0

> mdadm: giving up.

> mdadm: Found some drive for an array that is already active: /dev/md/1

> mdadm: giving up.

`mdadm --assemble --run --force --update=resync /dev/md2 /dev/sdb4 /dev/sda4`

Did not really help, the RAID started with some of the disks but not all.

Running the command `mdadm --manage /dev/md0 --add /dev/sde2` addedd the missing disk and started recovery.

Personalities : [raid1] [raid0] [raid6] [raid5] [raid4] [raid10] 
md2 : active raid1 sda4[1]
      5855934464 blocks super 1.2 [2/1] [_U]
      
md126 : active raid1 sdf3[0] sdb3[4] sda3[5] sde3[6]
      2095104 blocks super 1.2 [4/4] [UUUU]
      
md0 : active raid1 sde2[6] sdb2[4] sdf2[0] sda2[5]
      2095104 blocks super 1.2 [4/3] [UU_U]
      [=========>...........]  recovery = 45.2% (949440/2095104) finish=0.1min speed=158240K/sec
      
md1 : active raid1 sdf4[0]
      7809438720 blocks super 1.2 [2/1] [U_]

