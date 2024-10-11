# HolyStone HS175D Connection Investigation And Fun.

## Objectives
* Look into why there are so many people can't connect their mobile device to a HS175D drone, and investigate if it has been caused by updated software/firmware.
* Learn something about current mass produces embedded systems along the way.
* Make the info available.  Owners of the specific device might find the info useful, but hopefully it will describe lots of steps that can be applied to many other embedded devices.
* Have fun.  This is a hobby, there is no point if its not fun.
* Maybe fix a drone.

## Introduction
I’ve been on the hunt for an affordable GPS drone and recently came across the HolyStone HS175D. On paper, the specs looked promising, and the second-hand prices were pretty tempting. Like many budget drones, this model uses one RF link between the controller and the drone for basic control, and a separate link to your phone for things like video streaming and more advanced features.
As I dug deeper into reviews, I noticed a common complaint popping up, people just couldn’t get their phones to connect to the drone. Sure, some issues were due to needing a phone capable of a 5GHz connection or forgetting to turn off mobile data, but a lot of users weren’t making those mistakes. Some even said their phones used to connect, but now they didn’t.
That’s when I started wondering: Could there be something bigger going on here? With so many complaints, could the manufacturer have pushed a software or firmware update that unintentionally bricked these drones for users? I wanted to if I could prove that the manufacturer was to blame.  Yes I know that is biased and not objective, but it was what drove me to look further. 

## The purchase
I ended up finding a unit on eBay that was listed as "working well but with a connection problem," and the price was low enough to make it worth buying for some investigative fun. When it arrived, the drone did exactly what the seller described. It flew just fine and responded to the controller, but no matter what I did, I couldn’t get the app to connect. Oddly enough, the 5G access point was there, and I could even connect my phone to it, but the app just wouldn’t recognize the connection.

## What the internet says
So, what was going on? Some people suggested the issue was tied to different versions of the app, while others thought it might have been caused by a firmware update.
As it turns out, Holy Stone probably doesn’t even make the drone. After a bit more digging, I realised the HS175D is nearly identical to the Syma X30Pro and maybe a few other models floating around under different names. 

## Software
Following the suggesting that it might be linked to the phone app, I spent an entire evening downloading older versions from sketchy websites I’d rather not revisit, testing them one by one.  I tried both the Holy Stone apps and the Syma apps. And at the end of it - nothing.  They all failed.

## Firmware
Neither Holy Stone nor Syma had any firmware files available on their websites, which led me to believe they don’t typically update the firmware. After scouring the internet, I couldn’t find any firmware updates at all.  If a firmware update did exist, it would either have to be downloaded from a server or be embedded in the app itself. 
I had thought about firing up Wireshark to see if the app was connecting to any servers for updates, but I never quite got around to it, also that app is clearly designed to work disconnected from the internet, and so wouldn't expect to be able to download new firmware. 
Instead, I decided to dig into a couple of versions of the app, pulling them apart to see if there were any files that looked like firmware patches. But after all that effort, I came up empty. It started feeling like the software side of things was a dead end. But what about the drone itself, could I get any information from that?

## Network interfaces
Scan

## Getting a root console

## Working hardware
buy
fly

## Get disk images
extract

## Updating firmware
dead end

## New config

## What's left 

## Was the manufacturer to blame?

## What was leant


