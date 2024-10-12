# HolyStone HS175D Connection Investigation And Fun.

## Objectives
* There are many people who [can't connect their mobile device to a HolyStone HS175D drone](Evidence_of_connection_problems), see if it is possible to understand why, and make sure that is wasn't a software/firmware update.
* Learn something about current mass produces embedded systems along the way.
* Make the info available.  Owners of the specific device might find the info useful. Hopefully it will describe lots of steps that can be applied to many other embedded devices.
* Have fun.  This is a hobby, there is no point if its not fun.
* Maybe fix a drone.

## Introduction
I’ve been in the market for an affordable GPS drone and stumbled across the HolyStone HS175D. On paper, the specs looked decent, and the second-hand prices were pretty tempting (suspicious).

As I started digging through reviews, a recurring issue kept popping up—people were having a problems trying to get their phones to connect to the drone. Now, some of this was down to needing a 5GHz capable phone or forgetting to turn off mobile data, but plenty of users weren’t making those mistakes. Some even said it used to work fine, then suddenly stopped.





That got me thinking: could there be something bigger going on? With so many people reporting the same issue, could a software or firmware update from the manufacturer have bricked these drones? I was intrigued to see if I show that it was the manufacturer’s fault. Yes, I know that’s not exactly an objective approach, but hey, it’s what drove me to dig deeper. 

## Description of the device
This is a small sub 250g quadcopter with GPS and optical flow for stability, 4 brushless motors for power and a 4k image sensor, but maybe not 4k video. Like many budget drones, this model uses one RF link (in this case 2.4GHz) between the controller and the drone for basic control, and a separate (5GHz) link to your phone for an app to do things like things like video streaming and more advanced control features. 
The HS175D is nearly identical to the Syma X30Pro and maybe a few other models floating around under different names, but I have worked out that Syma are probably the actual manufacturer.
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
I switched the serial converter over to the wires connected to the main control board—two were clearly power, but the other two looked like they could be serial. And this time, it actually came to life! The output was a mix of binary characters, but there were a few readable strings in there too, suggesting the WiFi had started up and finished its initialisation. Nothing I didn’t already know, though. The total silence that followed made me think these messages were coming from the WiFi module, and it should’ve handed over control to the main board at that point. Still, at least I’d managed to get some response and confirmed my serial converter was doing its job.


## Working hardware
buy
With the replacement camera board in the drone and some careful reassembly I was able to run it up and connect in.  Incidentally I could now test both the Holy Stone app and the Syma, app. I preferred the Syma app, but there wasn't a lot in it.
The drone flies as it supposed to do, but I prefer my old DJI Phantom 3 Advanced that I have been using for some time.  This device is lighter and I can fly it safely closer to people by the camera isn't stabilised and the image quality is no where near as good. 

## Get disk images
With a root shell it should be easy to download the current disk images using the "dd" command. I took a wrong turn thinking that I could run adb shell with the command directly from windows and pipe the output into a file on my laptop.  The command appeared to work, but there must be some ascii translation going on, maybe just the carriage returns, as the resultant file would not read as a squashfs file system.
The right answer was to put in the SD card before booting.  This gets mounted to /mnt, and then you can download the partitions with the command dd if=/dev/mtd???x > /mnt/mtd???x.bin.  This worked just fine and the files could be opened on another Linux machine.

## Updating firmware
dead end
Then took the he plunge.

## New config
Need to do this and get an answer.

## What's left
I could
* Check if the software ever tries to download any files from a server.
* I could update my working board to have the slightly newer firmware from the non working board, but I'm sorry if pleased with myself that I have resisted doing this, as it works perfectly at the moment, and I'm more likely to brick it than improve it.

## Was the manufacturer to blame?
Well I think I can say that my particular drone probably failed because if a hardware error, most likely the front camera. So there is no obvious smoking gun indicating that the manufacture directly caused to problem. But...
Well there is a big but (no sniggering at the back), it would have been possible for the software to be written in a manner that was tolerant of the fault. No, the front facing camera wouldn't work, but optical flow, follow me, waypoints and there downward facing camera would have. It just needed the code writing to detect the failure, and not access the device, rather than performing a very in elegant segmentation fault. I obviously can't know what proportion of the failed units have the same cause, but it is quite possible that the same failure is common. Which indicates poor design, or manufacture.

## What was learnt
It was an interesting journey, picking up a few new pointers for dealing with this sort of embedded board, and applying a some analysis and diagnosis skills.
* I discovered that some embedded  Linux boards run a form of Android, and can be accessed by the an app called adb.
* I should make more effort to access a target over it network, rather than pulling it to bits. Actually who an I kidding, I'll still want to pull it apart and have a look inside. 
* I now know that I don't enjoy flying this drone. So I will probably sell it on, and put the money towards another project.

[Useful Links And Resources](Useful_Links_And_Resources)