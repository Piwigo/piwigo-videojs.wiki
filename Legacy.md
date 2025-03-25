### Display Video
Sample output
![Sample output](https://github.com/xbgmsharp/piwigo-videojs/wiki/screenshot.jpg)

### Display Video Metadata
Sample output

![Sample output](https://github.com/xbgmsharp/piwigo-videojs/wiki/PWG_Video_Metadata.png)

### Batch Manager

The plugin support the 'Batch Manager' feature from Piwigo. It works in 'global mode' as well as 'single mode'.
It integrate the automatic synchronization of metadata and poster creation for videos.
![Sample VideoJS Batch Manager](https://github.com/xbgmsharp/piwigo-videojs/wiki/PWG_batch_manager.png)

### Photo Edit

The plugin support the 'Photo Edit' feature from Piwigo. It is split in 2 tabulations.

The first tab call ``VideoJS`` display all (useful) metadata of the video as well as poster video source and thumbnail, etc related to the Piwigo integration.
![Sample VideoJS photo edit](https://github.com/xbgmsharp/piwigo-videojs/wiki/PWG_photo_edit.png)

The second tab call ``Rotate`` allows to set the rotation parameter in the database.
It appears only on video supported by the VideoJS plugin.
It reads the value from the database. It is useful for video that does not include the rotation metadata.
It is use in conjunction with the [videojs-rotatezoom plugin](https://github.com/xbgmsharp/piwigo-videojs/wiki/Configuration#videojs-zoomrotate).
There is no action done on the video neither on poster.
![Sample VideoJS photo edit rotate](https://github.com/xbgmsharp/piwigo-videojs/wiki/PWG_photo_edit_rotate.png)

## Customize the HTML5 video player

The plugin allow to customize the HTML5 video player setting and skins.
![Sample VideoJS Config](https://github.com/xbgmsharp/piwigo-videojs/wiki/PWG_config.png)

## Synchronization of metadata and poster creation for videos

The plugin provide an automatic synchronization of metadata and poster creation for videos.
![Sample VideoJS Sync](https://github.com/xbgmsharp/piwigo-videojs/wiki/PWG_sync.png)
