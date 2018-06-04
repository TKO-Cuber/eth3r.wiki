

# Welcome to the Eth3r wiki!

This place lays out the current status of Eth3r, and helps plan for the future.


## What is Eth3r???
Eth3r is a custom firmware generator. It's a side-project by me that turned into a hobby and a pass-time. Eth3r can generate custom firmwares for various devices (as of now limited to iPhone2,1 6.1.3), jailbreak, and bypass Setup.app on all versions of iOS supported by Eth3r.

## What Eth3r is *not*
- a jailbreak tool

While Eth3r *can* jailbreak firmwares, it extracts already existing jailbreak `.tar`s to `/`, meaning you need a jailbreak we can extract to `/` to jailbreak firmwares.

- a full iCloud bypass tool

Yes, you can remove Setup.app, but this is **not** meant for unlocking stolen iphones! The only real purpose is making my life easier in testing firmwares without having to go through Setup.app every dang time.

## Where we are now (What eth3r can do)

1. Generate custom RootFS and pack into Sn0wbreeze IPSW
2. Jailbreak the Firmware (provided it's on 6.1.3)
3. Bypass iCloud Lock / `Setup.app` screen (universal method- works on *all* devices/versions!)

## Upcoming changes (eta son (?))

1. Install custom `.deb`s to Cydia's Autoinstall location (maybe even directly install without Cydia?)
2. Add support for more versions/devices (especially for jailbreaking)

## Future Changes (may take a while... or never idk)

1. Generate full firmwares, not just `RootFS` image (this could be tough... read the "Challenges" section)
2. Jailbreak using my own Kernel and `fstab` patches (not too bad as long as I can figure out `xpwntool`)
3. Use `iBoot32Patcher` to do `iBSS`, `iBEC`, `iBoot`, and `LLB` patches

## Challenges

1. Generating the Full Firmware
    I've played around with `xpwntool` and can't seem to figure it out... if anyone has any insights to getting iBSS, iBoot, etc. patches working and decrypting with `xpwntool`, feel free to drop a message or issue.


## Writeup of Eth3r

Coming soon???