## HTML5 tag
Those settings allow you to define the default behavior of the player, like Autoplay, Loop, etc...

## plugin setting
### Skin
Skin are from [video-js-skins-channel](https://github.com/pluckee/video-js-skins-channel)
More skins are available at [VideoJS Skins](https://github.com/videojs/video.js/wiki/Skins)

### CustomCSS
CustomCSS field allow you to create your own skin directly from the [VideoJS website](http://www.videojs.com/).

Once customize, click on "Embed This Player" and copy the custom HTML style code section into the CustomCSS textarea.

Sample style to copy and paste:

    <style type="text/css">
      .vjs-default-skin { color: #b05757 }
      .vjs-play-progress, .vjs-volume-level { background-color: #3881a9 }
      .vjs-control-bar, .vjs-big-play-button { background: rgba(146,63,63,0.7) }
    </style>

Please note that CustomCSS field can only apply to the default skin.

### Max Width
The original video size is keep as long as it is below the max_width parameter in the admin panel.
If the video is HDReady (1280*720) or FullHD (1920*1080), the video will be scale via an impressive math formula (divide by 2).

The display resolution will for HDReady will be 640*360 and for FullHD 960*540.

## VideoJS Plugin
I develop some VideoJS plugin for my need. I integrate them into piwigo.

* [videojs-rotatezoom](https://github.com/xbgmsharp/videojs-rotatezoom): allow to rotate and zoom a video with the poster. It useful for video taken from mobile device.
* [videojs-thumbnails](https://github.com/brightcove/videojs-thumbnails): displays thumbnail images over the progress bar.
* [videojs-watermark](https://github.com/xbgmsharp/videojs-watermark): displays watermark over the video.

Those only work using the HTML5 player and not when the player fallback to Flash.

More plugins are available at [VideoJS Plugins](https://github.com/videojs/video.js/wiki/Plugins)

### videojs-zoomrotate
To use this plugin, you need to install [rotateImage plugin](http://piwigo.org/ext/extension_view.php?eid=578) (to set manual rotation), or [synchronize](https://github.com/xbgmsharp/piwigo-videojs/wiki#semi-auto-add-video-using-synchronize-tab) the video.

It will rotate the video as per screenshot below.

Note that iOS device does have the rotation Atom, therefor have the correct orientation.

### videojs-thumbnails
To use this plugin, you need to create one or multiple thumbnail every specified second.

It will displays the thumbnail in the progress bar as per screenshot below.

You can change the thumbnail layout by modifying the class '.vjs-thumbnail' in the file 'video-js/videojs.thumbnails.css' to your need.

For example:

    border-style: solid;
    border-width: 1px;
    border-color: red;
    -webkit-border-radius: 10px;
    -moz-border-radius: 10px;
    border-radius: 10px;
or:

    border:5px solid red;

### videojs-watermark
To use this plugin you need to activated watermark in the Piwigo configuration, 'Administration' -> 'Configuration' -> 'Options' -> 'Watermark'.

You can change the watermark layout by modifying the class '.vjs-watermark' in the file 'video-js/videojs.watermark.css' to your need.

It will displays the watermark over the video as per screenshot below.

## Screenshot
### Sample configuration menu
![Sample configuration menu](https://github.com/xbgmsharp/piwigo-videojs/wiki/config.png)

### Sample output
![Sample output](https://github.com/xbgmsharp/piwigo-videojs/wiki/screenshot.jpg)

### Sample output with videojs-zoomrotate
![Sample output with videojs-zoomrotate](https://github.com/xbgmsharp/piwigo-videojs/wiki/zoomrotate.png)

### Sample output with videojs-thumbnails
![Sample output with videojs-thumbnails](https://github.com/xbgmsharp/piwigo-videojs/wiki/thumbnail.png)

### Sample output with videojs-watermark
![Sample output with videojs-watermark](https://github.com/xbgmsharp/piwigo-videojs/wiki/watermark.png)
