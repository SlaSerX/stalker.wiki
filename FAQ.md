# How to run MAG420/MAG322/MAG324 on the portal version 4.9.X?

When you try to log in to the Stalker Middleware portal version 4.9.x, you may encounter an error Firmware of your STB is outdated. Please update it.

In order to log in to the portal, you should apply this [patch](https://wiki.infomir.eu/wiki/en:article/files/142999909/142999908/1/1579612763000/support.patch).

`Note!The proposed patch is recommended for authorization on version 4.9.30-4.9.35, for versions below, using the patch will not fix the above error.`

Put the patch in the directory  `/var/www/html/stalker_portal/`  and run the command:

`sudo patch -p1 < support.patch`

After execution of the patch, you must restart the STB. Authorization will be successful.

# How to run the MAG420/MAG422/MAG424 stbs on the 5.3, 5.4, 5.4.1, 5.5 PORTAL VERSIONS?

When you try to log in to the Ministra TV platform portal version 5.3, 5.4, 5.4.1 or 5.5 from the MAG420/MAG422/MAG424 STBs, you may encounter an error Firmware of your STB is outdated. Please update it.

To fix this error, follow these steps:

1. Apply the patch and make changes according to your version:

Ministra 5.5.0, Ubuntu 16.04

Put the [patch](https://wiki.infomir.eu/wiki/en:article/files/143002024/143002049/1/1582547954000/support_5_5_0.patch) in the directory `/var/www/stalker_portal/` and run the command:

`sudo patch -p1 < support_5_5_0.patch`

Download and unzip the archive with the [files](https://wiki.infomir.eu/wiki/en:article/files/143002024/143002050/1/1582547966000/550_16.zip)

Copy the contents of folder 550_16 to the stalker_portal folder:
`cp -r 550_16/* stalker_portal/`

2. Reset Smart Launcher apps.

If you add third-party apps that conflict with already working apps or there is another emergency, you can use the Reset all button. After pushing this button the default app list will be restored. It will consist from json-file that Ministra receives from the server every day at 10:00 10AM (EET) only. All basic applications will be saved. All the manually installed apps will be deleted.

1. Open tab  Applications. 
2. Choose Smart Launcher apps.
3. Press Reset all button.

![](https://wiki.infomir.eu/wiki/en:article/files/41124385/133047234/1/1564477670000/41.png)

4. Press Reset.

![](https://wiki.infomir.eu/wiki/en:article/files/41124385/120395123/1/1536674088000/reset_en.png)

`Note! After deleting the contents of the themes directory, the background and logo added to the portal will be removed, so it is recommended to back them up first.`

3. If there is a directory `stalker_portal/misc/themes` , remove its contents.
4. Reboot your STB and log in again.