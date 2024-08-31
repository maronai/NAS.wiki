Welcome to the NAS wiki!

# Recovering data

My NAS has been stopped woking. I had 2 RAID-1 Volumes, so I moved 1 disk from each volume to a PC running Ubuntu. I run `lsblk -f` whic showed the followings:

`sdb                                                                                               
├─sdb1 linux_raid_member 1.2   bt:3           c880c6d2-0181-d3aa-3fef-b0fff5f7a5ee                
├─sdb2 linux_raid_member 1.2   AS6204T-46D7:0 36c364b7-c2d1-24e3-f7cc-9f44cdc7614f                
├─sdb3 linux_raid_member 1.2   Sophy:126      e7fbbf52-7e74-1870-aadf-c8faba1e5bcd                
└─sdb4 linux_raid_member 1.2   Sophy:2        80801099-1c64-75b7-fd06-312f62d19a40                
sdc                                                                                               
├─sdc1                                                                                            
├─sdc2 linux_raid_member 1.2   AS6204T-46D7:0 36c364b7-c2d1-24e3-f7cc-9f44cdc7614f                
├─sdc3 linux_raid_member 1.2   Sophy:126      e7fbbf52-7e74-1870-aadf-c8faba1e5bcd                
└─sdc4 linux_raid_member 1.2   AS6204T-46D7:1 7b9a0243-dfca-39e1-8a45-f5657686734e                
`
