So, that's a quick explanation of the basic process eth3r uses to generate a custom rootfs.

This batch wrapper for xpwn is meant to be an alternative to sn0wbreeze and pwnagetool and the like.

This is the first major "programming" (quotes cuz it's batch) project I've done, and quite honestly my favorite programming project I've done so far.

Eth3r is currently very very limited in its use (really only for sure supports 6.1.3 N88AP currently) as of now, but if I can keep this project alive in my mind and not get bored or lose desire, I have pretty cool plans for this tool.

I am planning on making this an alternative to tools like sn0wbreeze, and improve on its work.

In the end, this tool should be able to generate a firmware for every iOS version and device, jailbreak it using patches (kernel, fstab, etc), verbose boot it using iBSS boot-arg patches, bypass setup.app, and more.

Luckily this just requires time on my part in figuring out what to patch for what effect. 

Currently in working on adding error-protection, like preventing extracting a p0sixspwn tar to '/' on iOS 11.3.

After this I'll add support for more iOS versions, which is easy and should happen fairly quickly.


After that I'll work on jailbreaking more firmwares, and luckily all that takes is me just having to figure out what to patch. Probably kernelcache, fstab, and more (services.plist? launchd? Idk)

After that it gets harder. Patching the ramdisk and 'img3's for being able to generate a full IPSW just requires me to figure out what options to use in 'xpwntool' to decrypt the stuff. Adding verbose boot support requires me to learn assembly language to learn where to patch the boot args, or at the minimum be able to locate the boot arg string in a disassembler.

It's a lot of work, but it'll be fun and (hopefully) result in a cool tool in the end :)

EDIT: Also, if you know anything about CFWs, verbose boot, decrypting firmware files, etc., then please tell me; it'd be fun to work with someone else haha