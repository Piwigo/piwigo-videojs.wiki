# piwigo-videojs

This place is mean to store the documentation of the plugin [piwigo-videojs](http://piwigo.org/ext/extension_view.php?eid=610).

Feel free to edit it, any contributions are appreciated.

[piwigo-videojs](http://piwigo.org/ext/extension_view.php?eid=610) has 2 main function:
* Add the open source HTML5 video player [VideoJS](http://www.videojs.com/) for the web gallery [Piwigo](http://piwigo.org).
* Synchronization of metadata information and poster creation for videos.

## Admin Menu
[[Synchronize]] Details the admin Synchronize menu

[[Configuration]] Details the admin Configuration menu

## Add video

### Manualy add video and poster
* Create a new album (MyVideoClip) via the admin panel or directly in your 'galleries' directory.
* Upload your video into the new album (eg: galleries/MyVideoClip/video1.mp4).
* In piwigo < 2.4, Create a directory in your new Album call 'thumbnail'
* In piwigo < 2.4, Upload the poster image with the prefix 'TN-' into the new thumbnail directory (eg: galleries/MyVideoClip/thumbnail/TN-video1.jpg)
* In piwigo > 2.4, Create a directory in your new Album call 'pwg_representative'
* In piwigo > 2.4, Upload the poster image with NO prefix into the pwg_representative directory (eg: galleries/MyVideoClip/pwg_representative/video1.jpg).
* Synchronize as usual, 'Administration' -> 'Tools' -> 'Synchronization'

### Semi-auto add video using [[Synchronize]] tab
* Create a new album (MyVideoClip) via the admin panel or directly in your 'galleries' directory.
* Upload your video into the new album (eg: galleries/MyVideoClip/video1.mp4).
* Synchronize as usual, 'Administration' -> 'Tools' -> 'Synchronization'
* Go to the VideoJS plugin page  'Administration' -> 'Plugins' -> 'VideoJS' -> 'Synchronization'
* Run the Synchronization.

### Mobile device video
Mobile video are encode in h.264, at least for iOS and Android.

#### iOS video
iOS generate video with file extension '.mov' but if you rename to '.mp4', it just works.
No transcoding is need.

By default the video include GPS data. It also include rotation metadata.

#### Android video
The file are in '.mp4' by default.
No transcoding is need.
However the file never include the GPS data.

## Requirement
* The video clip must be a support format (mp4, ogg, webm or MP4, OGG, WEBM) and must contain no space neither special character.
* The poster must have the same size (width and height) of the video.
* The poster must be in the subdirecotry of the album in 'thumbnail' or 'pwg_representative'.
* In piwigo < 2.4, The poster must have the prefix 'TN-'.
* The poster can be a '.jpg' or '.png' file.

Sample layout in piwigo > 2.4:

    galleries
    └── Videos
        ├── video1.mp4
        ├── video2.ogv
        ├── pwg_representative
            ├── video1.jpg
            └── video2.png 

Sample layout in piwigo < 2.4:

    galleries
    └── Videos
        ├── video1.mp4
        ├── video2.ogv
        ├── thumbnail
            ├── TN-video1.jpg
            └── TN-video2.png

## Independent note from the plugin or Piwigo

Ensure your webserver is returning the correct mime-types. You can test using the following command or using the Web Console in Firefox.

    $ wget -Sv -O /dev/null http://localhost/piwigo/galleries/videos/video1.ogv
    --2013-07-01 11:13:17--  http://localhost/piwigo/galleries/videos/video1.ogv
    Resolving localhost (localhost)... 127.0.0.1
    Connecting to localhost (localhost)|127.0.0.1|:80... connected.
    HTTP request sent, awaiting response...
    HTTP/1.1 200 OK
    ...
    Content-Type: video/ogg
    Length: 438268 (428K) [video/ogg]
    Saving to: ‘/dev/null’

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

