# Using APFS snapshots to clone your main drive

Apple's new APFS filesystem brought one significant feature. It's called snapshots. What it means is that you can view all files from one particular moment in time. All of them. And consistent. More on it in WWDC 2019 Session [What's New in Apple File Systems](https://developer.apple.com/videos/play/wwdc2019/710/).

Before you had to boot to _Recovery_ or to _Installer_ to be able to unmount the main drive - **you can't make consistent backup from running system unless you have snapshots**.

Of course you can use _SuperDuper!_ or _Carbon Copy Cloner_ but I don't want to pay for any of that.

It's a good practice to have a clone of your main drive and test system updates (or other risky stuff) on the clone first. This way, if something breaks you still have working copy of your system.

## Making snapshot

## Restoring from snapshot

## Copying EFI partition over to clone drive