---
title: Upgrade PS3 Slim from HDD to SSD (2026)
description: A laggy PS3 Slim runs properly again after swapping the original hard drive for a $55 SSD. The swap was easy, the full backup and restore was not worth it.
date: 2026-12-27
topic: tech
tags: [playstation, ps3, upgrade]
---

*Links marked with \* are affiliate links — I may earn a small commission if you purchase through them, at no extra cost to you.*

My SO's PS3 was so laggy that we couldn't play games on it. Even the main menu lagged. I tried Rebuild Database from the Safe Mode menu (hold the power button until it beeps twice) and nothing changed. The console still powered on, so in November I replaced the hard drive with a 250GB SSD for $55. The lag is gone and games run again.

The console is a CECH-2001A, which is a PS3 Slim even though it doesn't feel slim. The stock drive showed 88GB free out of 111GB.

![PS3 System Information screen showing system software version 4.93 and 88 GB free of 111 GB](/assets/images/posts/ps3-ssd/system-info.webp)

## What I bought

- [PNY CS900 250GB 2.5" SATA SSD*](https://www.amazon.com/dp/B07XZLW68F?tag=sarinawhite04-20), $55
- [Reusable electric air duster*](https://www.amazon.com/dp/B0F5HNWHTX?tag=sarinawhite04-20), which turned out to be overkill

The PS3 supports drives up to 1TB, but larger drives cost more and Skyrim is only about 5.5GB. 250GB is plenty.

You also need a small screwdriver and an external USB drive. A microfiber cloth is nice to have.

## What I'd do

This is the order I'd follow if I did it again:

1. Back up saves to the cloud or a USB drive. I used the cloud.
2. Sync trophies to PSN. From the main menu, go to Playstation Network, hover over Trophy Collection, press Triangle, and choose Sync With Server.
3. Put the PS3 system update on an external drive.
4. Swap the drive.
5. Install the update, sign back in, and redownload the games.

I also made a full backup of the PS3, and the restore failed. I'd skip it. More on that below.

## Preparing the external drive

You don't need to format the new SSD yourself, the PS3 does that. The external drive is the one that needs prep. The PS3 asks for its system update over USB, and it only recognizes the drive if it's set up the right way: an **MBR** partition table, formatted as **FAT32**. I formatted mine to FAT32 first and the PS3 still didn't see it, which is how I found out about the MBR requirement.

I used Windows 11 and a spare [WD Easystore 2TB portable drive](https://www.bestbuy.com/product/wd-easystore-2tb-external-usb-3-2-gen-1-portable-hard-drive-black/JXTHCJVLLX/sku/6406513). The PS3's official max for external drives is 2TB, though people have reported larger drives working ([source](https://github.com/aldostools/webMAN-MOD/issues/928)). A much smaller, cheaper drive is fine.

### Convert to MBR

Run this in a terminal. `clean` erases everything on the disk, so check the disk number first.

```
diskpart
list disk
select disk X
clean
convert mbr
exit
```

Replace `X` with the number of your external drive from `list disk`.

### Make Windows see the drive again

After `clean`, the drive no longer shows up as a usable volume, so [guiformat](https://ridgecrop.co.uk/index.htm?guiformat.htm) didn't list it. I used Disk Management to give it a drive letter first:

1. Right-click the black "Unallocated" bar and choose **New Simple Volume**, then Next.
2. Leave the size at the maximum.
3. Assign a drive letter (D: or E: or whatever is free). Without one, the drive won't appear in File Explorer.
4. On the Format Partition screen, choose **Do not format this volume**, then Next and Finish. FAT32 isn't an option there, which is what guiformat is for.

### Format as FAT32

Open guiformat and select the drive letter. I kept the default partition size (mine auto-selected the ~32KB one). Give it a simple name like "backup" with no special characters.

### Add the system update

Download the update from [Sony's PS3 system software page](https://www.playstation.com/en-us/get-help/ps3-system-software/). Sony's instructions are to create a folder named `PS3` on the drive, a folder named `UPDATE` inside it, and save the file there as `PS3UPDAT.PUP`:

```
PS3/
  UPDATE/
    PS3UPDAT.PUP
```

## Swapping the drive

![Underside of a PS3 Slim on a towel, next to a screwdriver kit, a microfiber cloth, cleaning brushes, and an electric air duster](/assets/images/posts/ps3-ssd/ps3-ready-for-swap.webp)

I followed [this Instructables guide](https://www.instructables.com/Upgrade-Your-PS3s-Hard-Drive/). It's from 2008 and upgrades to a bigger HDD rather than an SSD, but the steps mostly matched.

The part that confused me was getting the old drive out of its metal holder. I expected it to slide out and it didn't. Tip the drive lengthwise toward one side, and the other side pops out. It's easier to see than to explain, and [this video shows it at 1:50](https://www.youtube.com/watch?v=6QdgNv40d1A&t=110s).

The bay was not very dusty, and replacing the drive isn't invasive at all, so I didn't need the air duster. A microfiber cloth is enough to wipe down the holder. It's also a good time to wipe down the outside of the PS3 while it's off the TV stand.

## First boot

With the SSD in, the PS3 asked for the system update:

![PS3 message saying no applicable update data was found and to connect storage media containing version 4.93 or later](/assets/images/posts/ps3-ssd/update-required.webp)

Plug in the external drive and press START and SELECT at the same time. The PS3 also formats the new SSD for you. To start that, hold START and SELECT for at least 5 seconds:

![PS3 message saying the system storage will be formatted, with instructions to hold START and SELECT for at least 5 seconds](/assets/images/posts/ps3-ssd/system-format.webp)

## Skip the full backup

Before the swap, I backed up the whole PS3 to the external drive from **Settings > System Settings > Backup Utility**. It took about 30 minutes. The restore got to 100% and then failed with error 800283F0:

![PS3 restore screen at 100% with the message "The restore operation could not be completed. The system will restart. (800283F0)"](/assets/images/posts/ps3-ssd/restore-failed.webp)

It brought back the profile name, but I still had to log back in. Backing up saves separately and redownloading the games is the better route.

Purchased games are under **PlayStation Network > Account Management > Transaction Management > Download List** ([steps with more detail](https://delistedgames.com/get-your-delisted-playstation-3-games-back/)). I do worry about what happens to that list when the PS3 store eventually goes down, so I'd download anything you care about while it still works.

## Was it worth it?

Definitely. We've since played through Final Fantasy XIII on it, and it worked perfectly the entire time.

If an old console still powers on but everything is slow, try a new drive before giving up on it. Just keep your saves somewhere that doesn't depend on a full restore working.
