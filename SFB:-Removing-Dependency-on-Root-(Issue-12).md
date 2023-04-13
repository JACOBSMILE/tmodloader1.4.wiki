# Software Field Bulletin (April 12, 2023)

Regarding [Issue 12](https://github.com/JACOBSMILE/tmodloader1.4/issues/12)

As part of security hardening efforts, the tModLoader 1.4 container has been updated to remove the dependency of the Root user in the container as of April 12, 2023. 

This update will break existing Docker start scripts which map world and mod directories to host directories. 

Prior to this change, containers which map world directories will use something like this: 

```bash
-v $TMOD_WORLDS:/root/.local/share/Terraria/tModLoader/Worlds
-v $TMOD_WORKSHOP:/root/terraria-server/workshop-mods
```

Note the use of the /root/ directory. This will no longer be accessible during the start of the container, and thus, will need to be updated to the following:

```bash
-v $TMOD_WORLDS:/home/terraria/.local/share/Terraria/tModLoader/Worlds
-v $TMOD_WORKSHOP:/home/terraria/terraria-server/workshop-mods
```

... Where $TMOD_WORLDS is a HOST directory where your worlds are stored, and $TMOD_WORKSHOP is a HOST directory where your mods are stored.

For the time being, the container will notify you upon launch that this change has happened, and you will need to update your configuration. To disable the update notice upon starting the container, set the `UPDATE_NOTICE` environment variable equal to 'false'. 
