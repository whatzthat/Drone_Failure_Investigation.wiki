# HolyStone HS175D Connection Investigation And Fun.

This record of my work looking into a connection fault is probably has missing bits.  Some are to make it easier to follow, but I'm sure there must be some useful ones.  One of my problems is that the time I get to do this stuff is often in very small chunks, so I try something for a few minutes and then have to put it down till the next evening, but that just the way it is when you have responsibilities in the real world.  However it does make recording all of the right and the wrong steps pretty tricky (must try harder).

## Objectives
* There are many people who [can't connect their mobile device to a HolyStone HS175D drone](Evidence_of_connection_problems), see if it is possible to understand why, and make sure that is wasn't a software/firmware update.
* Learn something about current mass produces embedded systems along the way.
* Make the info available.  Owners of the specific device might find the info useful. Hopefully it will describe lots of steps that can be applied to many other embedded devices.
* Have fun.  This is a hobby, there is no point if its not fun.
* Maybe fix and fly a drone.

## Introduction
I was looking at affordable GPS drones and stumbled across the HolyStone HS175D. On paper, the specs looked decent, and there were a number of them going on Ebay at pretty good prices.
![serial console](https://github.com/user-attachments/assets/66473a98-c03e-429e-ae93-53fb80d648ab)


As I started digging through the Ebay adds and online reviews, a recurring issue kept popping up, people were having a problems trying to get their phones to connect to the drone. Now, some of this was down to needing a 5GHz capable phone or forgetting to turn off mobile data, but plenty of users weren’t making those mistakes. Some even said it used to work fine, then suddenly stopped.

That got me thinking: could there be something bigger going on? With so many people reporting the same issue, could a software or firmware update from the manufacturer have bricked these drones? I was intrigued to see if I show that it was the manufacturer’s fault. Yes, I know that’s not exactly an objective approach, but hey, it’s what drove me to dig deeper. 

## Description of the device
This is a small sub 250g quadcopter with GPS and optical flow for stability, 4 brushless motors for propulsion and a 4k image sensor, but maybe not 4k video. Like many budget drones, this model uses one RF link (in this case 2.4GHz) between the controller and the drone for basic control, and a separate link (5GHz) to your phone for an app to do things like things like video streaming and more advanced control features. 
The HS175D is nearly identical to the Syma X30Pro and maybe a few other models floating around under different names, but I think that Syma are probably the actual manufacturer.
It has a micro SD card slot, to provide storage for the pictures and videos, and it sold in the UK for less than £200 new.

## The purchase
To get started I needed a device that exhibited the fault. I  ended up finding a unit on eBay that was listed as "working well but with a connection problem," and the price was low enough to make it worth buying for some investigative fun. When it arrived, the drone did exactly what the seller described. It flew just fine and responded to the controller, but no matter what I did, I couldn’t get the app to connect. Oddly enough, the 5GHz access point was there, and I could even connect my phone to it, but the app just wouldn’t recognize the connection.

## What the internet says
So, what was going on? Some people suggested the issue was tied to different versions of the app, while others thought it might have been caused by a firmware update.
As it turns out, Holy Stone probably doesn’t even make the drone. After a bit more digging, 

## Software
Following the suggesting that it might be linked to the phone app, I spent an entire evening downloading older versions from sketchy websites I’d rather not revisit, testing them one by one.  I tried both the Holy Stone apps and the Syma apps. And at the end of it - nothing.  They all failed.

## Firmware
Neither Holy Stone nor Syma had any firmware files available on their websites, which led me to believe they don’t typically update the firmware. After scouring the internet, I couldn’t find any firmware updates at all.  If a firmware update did exist, it would either have to be downloaded from a server or be embedded in the app itself. 
I had thought about firing up Wireshark to see if the app was connecting to any servers for updates, but I never quite got around to it, also that app is clearly designed to work disconnected from the internet, and so wouldn't expect to be able to download new firmware. 
Instead, I decided to dig into a couple of versions of the app, pulling them apart to see if there were any files that looked like firmware patches. But after all that effort, I came up empty. It started feeling like the software side of things was a dead end. But what about the drone itself, could I get any information from that?

## Network interfaces
Connecting into the 


## Getting a root console
We have all seen it.  On many embedded boards there is a console, and often it literally has the pins labelled Tx and Rx.  So what is a person to do,  I had to get to the board that the phone was trying to connect to.  These small drones are, well small, and the screws are very small.  In this case there were a dozen just holding the top shell on and each pair was different.  I decided to watch a [YouTube video](https://www.youtube.com/watch?v=F7NPY3tQ42U), where an HS175D was being dissembled, because it is always easier after watching someone else.  I found that I didn't have to do all the steps in the video.  Most notably, i didn't de-solder all of the arms to get to the lower parts, I just tucked then out of the way, and made sure I didn't pull too hard on the cables.

When I got the camera board off and lifted the metal screening I could see a pair of Tx and Rx pads.  Out came a serial to USB adapter, set to 3.3v and I soldered on two thin wires to the pads, booted the board and ... nothing. I tried all of the common baud rates and still nothing.  Sadly this was not going to be the way in on this board.  Maybe there was another pad that needed pulling high or low to make it work, but actually I tried most of those as well.


I switched the serial converter over to the wires that connect the camera board to the main control board.  On this 4 way connector, two are clearly power, but the other two looked like they could be serial. And this time, it actually came to life! The output was a mix of binary characters, but there were a few readable strings in there too, suggesting the WiFi had started up and finished its initialisation. Nothing I didn’t already know, though. The total silence that followed made me think these messages were coming from the WiFi module, and it should’ve handed over control to the main board at that point. Still, at least I’d managed to get some response and confirmed my serial converter was doing its job.

More internet research hit upon someone who had accessed a different drone via "adb" which I believe stands for Android Debugger.  The most striking part of this was that it used port 5555 which I had earlier seen was present on my board. 
I dived in and installed the tools. [Instructions for installing Android Tools](https://help.esper.io/hc/en-us/articles/12657625935761-Installing-the-Android-Debug-Bridge-ADB-Tool#:~:text=Installing%20ADB%20on%20Windows,-Windows%20Mac&text=Step%201%3A%20Download%20the%20platform,%E2%80%9D%2C%20and%20then%20press%20enter.)
I think I down loaded from [here](https://dl.google.com/android/repository/platform-tools-latest-windows.zip) but I can't vouch for it in any way.

I connected the laptop to the drone and ran
> adb connect 192.168.100.1:5555 \
> adb -s 192.168.100.1:5555 shell

Magic. I was in.  Could it really be that easy.  The observant among you will have realised that I could have got in like this without ever opening up the device at all.  Literally just power it on.  I downloaded the the [File Tree](File_Tree) and an ["ls -lR"](ls_lr), and a few other files to poke at without having the board up and running.

There was lots of useful stuff.  I could read the "/tmp/messages" which had logging from the current boot, and follow through the scripts that executed.  The messages file indicated that there had been a segmentation fault during boot.  A little more digging revealed that it was when an app called "img_trans" ran.  I could run the app directly from the command line, and that revealed the true problem.  One of the cameras was not available to the app.  It created a very strangely named file looking for setting, and then segmentation faulted.

So had the config been changed to point at a camera type that was incorrect, or had the driver been updated to a version that didn't work, or was it just more mundane and the camera wasn't connected or had failed.

## Working hardware
At this point I should have found a scope, or used my £10 logic analyser to look at the pins to the camera, but the chance of finding the pinout and the miniscule size of the connections, and a lack of time, deterred me from that path.
But I did find one of those Ebay traders with loads of HolyStone kit selling just the lower half of drone for around £20.  The picture showed it to have the board and cameras still installed.  After an exchange of messages to make sure that he was selling it as a working spare part, I made an order, and a few days later it came through the letter box in a padded envelope.

Before putting the new board in the drone, I booted it and choked that the app was running and hadn't crashed.  All looked well, so the drone was re-assembled with the new (old) lower parts. I should have got on with the job of finding the difference between the boards, but using my usual lack of self control, I instead took it straight outside and flew it. I wasn't brave or ambitious with the flight, and forgot to put in a memory card so didn't get any pictures, but the app worked, the GPS reported more than 20 satellites, and it flew and was quite controllable. 
At this point I tried both the

## Get disk images
With a root shell it should be easy to download the current disk images using the "dd" command, but you do need enough space to store the image. I took a wrong turn thinking that I could run adb shell with the command directly from windows and pipe the output into a file on my laptop.  The command appeared to work, but there must be some ascii translation going on, maybe just the carriage returns, as the resultant file would not read as a squashfs file system.
The right answer was to put in the SD card before booting.  This gets mounted to /mnt, and then you can download the partitions with the command 
> dd if=/dev/mtdblock4 > /mnt/mtdblock4.bin  
This worked just fine. I took a copy of all 6 partitions (0 to 5) but the sizes immediately told me it was partition 4 that had the good stuff as it was the largest.  The smaller partitions would be things like boot loaders and maybe some persistent parameters. mtdblock4.bin could be opened on a Linux machine using unsquashfs, Actually I used my normal windows laptop and WSL for most of the Linux stuff.

Obviously this technique was repeated for the other camera board, and the images could be diffed.  Some partitions were identical, one only had a test date change, but mtdblock4.bin was different.  Expanding up both, I could see that there were a few more files on one, but not anything significant.  There were a small number of config changes, but the drivers all appeared to be the same.

Does this mean that it can't be a driver of software error.  Well maybe but there were differences and I needed to rule them out.

## Updating firmware
The following paragraph describes a huge dead end of ill conceived ideas to update the firmware on the non working board,  you can skip it you want and jump to the right way to update the firmware.

The obvious way to do this was to assume that the boards were compatible and load the disk images from one onto the other.  Now this proved harder than I initially though.  You see it doesn't sound reasonable to expect a running system to keep working if you overwrite it root disk while it is running, so I had to find a way of running from a different partition using chroot while performing the update.  I tried mounting the copy of the fileing system as a file, but this cut down Linux refused to let me use the loop device that this requires.  Next I tried to extract the whole file system to the SD card, but a dos FAT file system didn't support the required links and permissions.  I then extended the squashfs file system that I had extracted to contain the new image.  Dug out another Linux machine and created a single partition big enough for the new squashfs, and write it to a blank SD card.  Then I could mount this from the shell.  Why squashfs? Well I checked the list of file systems that the OS understood and FAT and squashfs were the only candidates, and I had just ruled our FAT.  I could now finally ron chroot and move the root to my mounted SD card, and it worked.  Sort of. The root switched, but I could no longer see any devices in /dev so no way to write to the partitions.  I decided this was a dead end.

The right way to update the firmware, or maybe I should say the way I did it, because I'm pretty sure this is not the right way, and could easily brick the device.  I put the .bin files and my normal FAT SD card that I had used in the drone, and used dd to write it to the partition while it was still mounted as root.  Now this does sound stupid, but as it is squashfs, its sort of a gzip file, and the bits in use must be expanded to ram somewhere. So maybe this is why you can get away with it.  Any way I did one partition at first, but because that went so well I ended up doing all 6.

Did it make the camera work.  Did it buffalo. Still a segmentation fault.  I think this now is pretty near the end of the road, and says that it wasn't the firmware that caused it.  Actually there is still a small window of possibility that a firmware update would re-write some other embedded device (like and FPGA) and that I hadn't identified or reverted that, but I doubt that this is the case.

## New config
Need to do this and get an answer.  Basically the software is written not just for this model, but for a whole family of devices.  There appears to be the ability to configure the capabilities in a config file, and it does look for a copy on a small writable partition before running the default one. So write a new config without the forward looking camera and see if I can get the drone to boot without a segmentation fault, and the mobile app to connect.  I could possibly even write a script that uses adb and could provide it to other users to get there drone back running.  But this is still conjecture, and on the to-do list.

## What's left
I could
* Check if the software ever tries to download any files from a server.
* I could update my working board to have the slightly newer firmware from the non working board, but I'm a little pleased with myself that I have resisted doing this, as it works perfectly at the moment, and I'm more likely to brick it than improve it.

## Was the manufacturer to blame?
Well, I think I can say that my particular drone probably failed because of a hardware error, most likely the front camera or its link/interface to the camera board. There is no obvious smoking gun indicating that the manufacture directly caused the problem. But...

Well there is a BIG BUT (no sniggering at the back), it would have been possible for the software to be written in a manner that was tolerant of the fault. No, the front facing camera wouldn't work, but optical flow, follow me, waypoints and there downward facing camera would have. It just needed the code writing to detect the missing device, and not use it, rather than performing a very in elegant segmentation fault. I obviously can't know what proportion of the failed units have the same fault, but it is quite possible that the same failure is common. Which would indicates poor design, or manufacture.  It is unlikely that I will ever have a large enough sample to confirm this. I wonder how many failed drones there were on one of those Ebay pallets.

## What was learnt
It was an interesting journey, picking up a few new pointers for dealing with this sort of embedded board, and applying a some analysis and diagnosis skills.
* I discovered that some embedded  Linux boards run a form of Android, and can be accessed by the an app called adb.  How had I never come accross this in other devices I looked at, or read it on someone else's hacking description.
* I should make more effort to access a target over it network, rather than pulling it to bits. Actually who an I kidding, I'll still want to pull it apart and have a look inside. 
* I now know that I don't enjoy flying this particular drone. So I will probably sell it on, and put the money towards another project.

[Useful Links And Resources](Useful_Links_And_Resources)