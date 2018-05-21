

# Welcome to the Eth3r wiki!

This place lays out the current status of Eth3r, and helps plan for the future.
*****
**NOTE: THIS PAGE IS NO LONGER ACCURATE WITH THE RELEASE OF THE WINDOWS VERSION AND NEEDS UPDATING!**
*****
## Where we are now (What eth3r can do)

1. Generate custom `RootFS` image (tested on N88AP 6.1.3)
2. Jailbreak the Firmware (provided it's on 6.1.3-6.1.6)
3. Bypass iCloud Lock / `Setup.app` screen (universal method- works on all devices/versions)

## Upcoming changes (eta son)

1. Install custom `.deb`s to Cydia's Autoinstall location (maybe even directly install without Cydia?)
2. Add support for more versions/devices (especially for jailbreaking)

## Future Changes (may take a while... or never idk)

1. Generate full firmwares, not just `RootFS` image (this could be tough... read the "Challenges" section)
2. Jailbreak using my own Kernel and `fstab` patches (not too bad as long as I can figure out `xpwntool`)
3. Use `iBoot32Patcher` to do `iBSS`, `iBEC`, `iBoot`, and `LLB` patches

## Challenges

1. Generating the Full Firmware
    I've played around with `xpwntool` and can't seem to figure it out... idk. If I can figure out `xpwntool` then I could generate the full firmware.


## Writeup of what Eth3r does

First, display the awesome logo and credits. Now we promptly ask the user for firmware keys and the user's device model and iOS version and build number. We use the `set /p` command to set the input as a variable we can reference later.

`7za.exe  x -oIPSW "%Model%_%Version%_%Build%_Restore.ipsw" >NUL`

Should be easy enough to understand. `7za.exe x -oIPSW` calls 7za.exe (7zip), `x` tells it to extract it, and `-oIPSW` tells it to extract the files to a folder called 'IPSW'. Now for the `"%Model%_%Version%_%Build%_Restore.ipsw"`part. `%Model%` is one of the variables we asked the user for earlier, along with `%Version%` and `%Build%`. The `%` signs before and after a word indicate a variable. Also, `>NUL` just sends whatever output we get from the command to `NULL`, or just into the void if you will.
***
```
  cd IPSW
      dir /b /o-s>{temp}
        set /P rootfs=<{temp}
        del {temp}
      echo The rootfs name is %rootfs%
```

This above code is a bit more complex. Its job is to get the name of the original RootFS image, without having to read through a list of things like

```
if "%Model%"=="iPhone2,1" (
    if "%Version%"=="6.1.3" (
        set RootFS=048-2484-005.dmg
    )
    if "%Version%"=="6.1.6" (
        set RootFS=048-2506-005.dmg
    )
)
```
and stuff. Cuz that would take forever to program. 

What I did in the actual program relies on the fact that the RootFS is the largest file in the IPSW.

### Let's take this line-by-line

`dir /b /o-s>{temp}`

gets a list of the stuff in the current directory (IPSW), sorted from biggest to smallest, and send that data to a temporary directory.

`set /P rootfs=<{temp}`

Then, because we sorted the IPSW directory from biggest to smallest, we can set a variable named `rootfs` with the first contents of the temporary directory, which would be the biggest file, which is our RootFS. Magic? Nah.

`del {temp}`

remove the temporary directory... it's temporary after all. After this we just echo the RootFS name.
***
```
  rename "%rootfs%" "rootfs.dmg"
  cd ..
  dmg extract "IPSW/rootfs.dmg" "IPSW/decrootfs.dmg" -k %RootFS_Key%  >NUL
```
This block here first renames whatever the rootfs was (using the variable to reference the name without knowing it) to `rootfs.dmg` so we can actually not use a variable now.

Then because we were in the IPSW directory, we `cd` back one level, into the directory which contains all our executables and files. Then we use `dmg.exe` to decrypt the RootFS image with its firmware key, then redirect the output to `NUL` again.
***
The next lines don't really need a line-by-line. We grow the decrypted RootFS image to a size we can work with, then untar `Cydia.tar` and `P0sixspwn.tar` to `/` in order to jailbreak the OS and have Cydia installed.

 Now we remove a few files from `Setup.app` to render it useless, effectively bypassing iCloud Lock and skipping the setup when you first turn the device on. We also then remove a few SpringBoard string files and add our own to brand the OS. Then we untar a tar to `/` which installs SSH.
***
```
  copy dmg.exe IPSW >NUL
  cd IPSW
  dmg build "decrootfs.dmg" "%rootfs%"  >NUL
```

Now we go ahead and copy the dmg executable from earlier into the IPSW directory, `cd` into the IPSW directory, then rebuild the RootFS image as read only. 

Now, to make sure our new custom RootFS image has the same name as the original, we name it to `%rootfs%`, which is the variable from earlier that is the name of the original RootFS.

Then we display the nice little help message saying how to repack the RootFS into an IPSW, and bam.

:)