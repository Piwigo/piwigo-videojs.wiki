# piwigo-videojs

This place is mean to store the documentation of the plugin [piwigo-videojs](http://piwigo.org/ext/extension_view.php?eid=610).

Feel free to edit it and contribute.

This plugin add the open source HTML5 video player [VideoJS](http://www.videojs.com/) for the web gallery [Piwigo](http://piwigo.org).

## Howto
* Create a new album (MyVideoClip) via the admin panel or directly in your 'galleries' directory.
* Upload your video into the new album (eg: galleries/MyVideoClip).
* In piwigo < 2.4, Create a directory in your new Album call 'thumbnail'
* In piwigo < 2.4, Upload the poster image with the prefix 'TN-' into the new thumbnail (eg: galleries/MyVideoClip/thumbnail/TN-oceans-clip.jpg)
* In piwigo > 2.4, Create a directory in your new Album call 'pwg_representative'
* In piwigo > 2.4, Upload the poster image with NO prefix into the pwg_representative directory (eg: galleries/MyVideoClip/pwg_representative/oceans-clip.jpg).
* Synchronize

## Requirement:
* The video clip must be a support format and must contain no space neither special character.
* The poster must have the same size of the video.
* The poster must be in the subdirecotry of the album in thumbnail or pwg_representative.
* The poster must have the prefix 'TN-' if in thumbnail.
* The poster can be a '.jpg' or '.png' file.
* The original video size is keep as long as it is below the max_width parameter in the admin panel.
If the video is HDReady (1280*720) or FullHD (1920*1080), the video will be scale via an impressive math formula (divide by 2).
The display resolution will for HDReady will be 640*360 and for FullHD 960*540.

Sample layout:

    +-- honeymoon
    |-- hotel.png
    |-- video-from-plane.webm
    |-- video-from-ski.mp4
    +-- pwg_representative
    | +-- video-from-plane.jpg
    +-- thumbnail
    | +-- TN-video-from-ski.png

## Independent note from the plugin or Piwigo:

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

## Skin

Skin are from [video-js-skins-channel](https://github.com/pluckee/video-js-skins-channel)

## CustomCSS
CustomCSS Field allow you to create your own skin directly from the [VideoJS website](http://www.videojs.com/).

Then Click on "Embed This Player" and copy the custom HTML style code section into the CustomCSS textarea.

Please note that CustomCSS field can only apply to the default skin.


## Support
To get support, please create new [issue](https://github.com/xbgmsharp/piwigo-videojs/issues)

Help me improve the plugin, rate my [plugin](http://piwigo.org/ext/extension_view.php?eid=610), and if possible please send a greeting message to me ;)

