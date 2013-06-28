# piwigo-videojs

This place is mean to store the documentation of the plugin [piwigo-videojs](http://piwigo.org/ext/extension_view.php?eid=610).

Feel free to edit it and contribute.

This [plugin](http://piwigo.org/ext/extension_view.php?eid=610) add the open source HTML5 video player [VideoJS](http://www.videojs.com/) for the web gallery [Piwigo](http://piwigo.org).

## Synchronize tab
This tab extend the video support of Piwigo.

* Look for all the supported video by the plugin (mp4, ogg, webm or MP4, OGG, WEBM)
* Parse the metadata from each video (filesize, width, height, latitude, longitude) and push them to the DB.
    * Support of latitude, longitude required '[OpenStreetMap](http://piwigo.org/ext/extension_view.php?eid=701)' or 'RV Maps & Earth' plugin.
* Create a thumbnail at the selected second and push it to the DB.
    * If the movie is shorter, it fallback to 1 second.
* Overwrite any existing thumbnail if selected.
    * It does not check if the file exist, it use the 'representative_ext' field in the DB.
* Create a thumbnail in the output format JPG (.jpg) or PNG (.png).
* Apply an overlay on the poster creation if selected.
    * Useful if you want to distinct video file from image.

### Usage
* Copy the video to an album in your gallery.
* Synchronize as usual, 'Administration' -> 'Tools' -> 'Synchronization'
* Go to the plugin page  'Administration' -> 'Plugins' -> 'VideoJS' -> 'Synchronization'
* Run the Synchronization.

Go back to your album and you should see the thumbnail, Click on it and you should see the video with a poster, Click play and the video should start. Easy enough ;)

### Requirement
* Ensure you have ffmpeg install, eg: '/usr/bin/ffmpeg'.
* Ensure of permission to read and execute the video file.
* Ensure of permission to write in the 'pwg_representative' directory of your album.
* Ensure the presence of '[OpenStreetMap](http://piwigo.org/ext/extension_view.php?eid=701)' or 'RV Maps & Earth' plugin to allow latitude and longitude support.
* Thumbnail support for MP4 file require 'libfaac' 'libvo-aacenc' or 'libx264' to be installed on the system.
* Thumbnail support for WebM file require 'libvorbis' or 'libvpx' to be installed on the system.
* Thumbnail support for OGG file require 'libvorbis' or 'libtheora' to be installed on the system.
* Global information about video and the web, [Encoding files to .webm (VP8) and .mp4 (h.264) using ffmpeg](https://github.com/adexin-team/refinerycms-videojs/wiki/Encoding-files-to-.webm-%28VP8%29-and-.mp4-%28h.264%29-using-ffmpeg).

The command used to generate thumbnail is as following:

* for JPG ouput file:

``
ffmpeg -itsoffset -4 -i "$INFILE" -vcodec mjpeg -vframes 1 -an -f rawvideo -y "$OUTFILE"
``

* for PNG ouput file:

``
ffmpeg -itsoffset -4 -i "$INFILE" -vcodec png -vframes 1 -an -f rawvideo -y "$OUTFILE"
``

Change number 4 to generate thumbnail in different time.

I have test it successfully on video from my iPhone.

### Screenshot
![Sample syncronize ouput](https://github.com/xbgmsharp/piwigo-videojs/wiki/syncronize.png)

## Configuration tab

### HTML5 tag
Those settings allow you to define the default behavior of the player, like Autoplay, Loop, etc...

### Skin
Skin are from [video-js-skins-channel](https://github.com/pluckee/video-js-skins-channel)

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

### Screenshot
#### Sample configuration menu
![Sample configuration menu](https://github.com/xbgmsharp/piwigo-videojs/wiki/config.png)

#### Sample output
![Sample output](https://github.com/xbgmsharp/piwigo-videojs/wiki/screenshot.jpg)


## Add video
* Create a new album (MyVideoClip) via the admin panel or directly in your 'galleries' directory.
* Upload your video into the new album (eg: galleries/MyVideoClip).
* In piwigo < 2.4, Create a directory in your new Album call 'thumbnail'
* In piwigo < 2.4, Upload the poster image with the prefix 'TN-' into the new thumbnail (eg: galleries/MyVideoClip/thumbnail/TN-oceans-clip.jpg)
* In piwigo > 2.4, Create a directory in your new Album call 'pwg_representative'
* In piwigo > 2.4, Upload the poster image with NO prefix into the pwg_representative directory (eg: galleries/MyVideoClip/pwg_representative/oceans-clip.jpg).
* Synchronize

### Requirement
* The video clip must be a support format and must contain no space neither special character.
* The poster must have the same size of the video.
* The poster must be in the subdirecotry of the album in thumbnail or pwg_representative.
* In piwigo < 2.4, The poster must have the prefix 'TN-'.
* The poster can be a '.jpg' or '.png' file.

Sample layout in piwigo > 2.4:

    galleries
    └── Videos
        ├── video1.mp4
        ├── video2.ogv
        ├── pwg_representative
            ├── video1.jpg
            └── video2.jpg 

Sample layout in piwigo < 2.4:

    galleries
    └── Videos
        ├── video1.mp4
        ├── video2.ogv
        ├── thumbnail
            ├── TN-video1.jpg
            └── TN-video2.jpg

## Independent note from the plugin or Piwigo

Ensure your webserver is returning the correct mime-types.

Firefox will NOT play some video (Ogg and Webm) if the mime-type is wrong.

Place these lines in your .htaccess file (in Piwigo root directory) to send the correct mime-types to browsers

    AddType video/ogg .ogv
    AddType video/mp4 .mp4
    AddType video/webm .webm


Some web hosts, in trying to save bandwidth, gzip everything by default—including video files!

In Firefox and Opera, seeking will not be possible or the video may not play at all if a video file is gzipped.

If this is occurring to you please check your server / hosts and disable the gzipping of Ogg and other media files.

You can switch off gzipping for video files in your .htaccess file by adding this line:

    SetEnvIfNoCase Request_URI \.(og[gv]|mp4|m4v|webm)$ no-gzip dont-vary

## VideoJS Documentation

Please check [VideoJS](http://www.videojs.com/) Documentation for additional customizing information.

## Support
To get support, please create new [issue](https://github.com/xbgmsharp/piwigo-videojs/issues)

Help me improve the plugin, rate my [plugin](http://piwigo.org/ext/extension_view.php?eid=610), and if possible please send a greeting message to me ;)

