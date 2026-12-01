Fix MSI MPG321UX Volume Mount
==============================

The MSI MPG321UX mounts a volume containing a README and a link to companion software. This volume constantly remounts if you remove it
which is an annoying and consumer hostile persistence. There is no setting to disable it.

To fix this there are a few simple steps to follow:

Step 1: Get the volume's UUID
-----------------------------

With the monitor awake and the `NO NAME` volume mounted:

```zsh
diskutil info "/Volumes/NO NAME" | grep -E "Volume UUID|Type \(Bundle\)|File System Personality"
```

Example output:

```text
   File System Personality:   MS-DOS FAT12
   Type (Bundle):             msdos
   Volume UUID:               49D00007-FF63-36B9-9D69-6B3BE16866BB
```

The UUID comes from the monitor's firmware, so it **should** be the same for every Mac.

Step 2: Block the automount
---------------------------

Add a `noauto` entry to `/etc/fstab`

Edit the file with `sudo vifs`

Add this line, using the UUID you found:

```text
UUID=49D00007-FF63-36B9-9D69-6B3BE16866BB none auto ro,noauto
```

`auto` is required for the filesystem because the reported type might not be correct until after it mounts.

Step 3: Eject it
----------------

Eject it once to validate it doesn't return.

```zsh
diskutil eject "/Volumes/NO NAME"
```

Step 4: Further testing
-----------------------

Put the monitor to sleep or switch away via KVM and then switch back.

```zsh
ls /Volumes
```

`NO NAME` should not appear, and putting the monitor to sleep should no longer result in the disk not ejected properly warnings.
