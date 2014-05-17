# piwigo-videojs

This place is mean to store the documentation of the plugin [piwigo-videojs](http://piwigo.org/ext/extension_view.php?eid=610).

Feel free to edit it, any contributions are appreciated.

[piwigo-videojs](http://piwigo.org/ext/extension_view.php?eid=610) main goal is to provide an easy way to play video recorded on smart-phone.

To do so [piwigo-videojs](http://piwigo.org/ext/extension_view.php?eid=610) has 2 main function:
* Add the open source HTML5 video player [VideoJS](http://www.videojs.com/) for the web gallery [Piwigo](http://piwigo.org).
* Synchronization of metadata information and poster creation for videos.

## Admin Menu
[[Synchronize]] Details the admin Synchronize menu

[[Configuration]] Details the admin Configuration menu

## Add video

### Manualy add video and poster
* Create a new album (MyVideoClip) via the admin panel or directly in your 'galleries' directory.
* Upload your video into the new album (eg: galleries/MyVideoClip/video1.mp4).
* Create a directory in your new album call 'pwg_representative'
* Upload the poster image into the pwg_representative directory (eg: galleries/MyVideoClip/pwg_representative/video1.jpg).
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

By default video include GPS metadata and rotation metadata.

#### Android video
The file are in '.mp4' by default. No transcoding is need.

Video never include the GPS metadata but does include rotation metadata.

## Requirement
* The video clip must be a support format (mp4, ogg, webm or MP4, OGG, WEBM) and must contain no space neither special character.
* The poster must have the same size (width and height) of the video.
* The poster must be in the subdirectory of the album in 'pwg_representative'.
* Multiple source must be in the subdirectory of the album in 'pwg_representative'.
* The poster can be a '.jpg' or '.png' file.

Sample layout in Piwigo:

    galleries
    └── Videos
        ├── video1.mp4
        ├── video2.ogv
        ├── video3.webm
        └── pwg_representative
            ├── video1.jpg         -- Poster of Video1
            ├── video1.webm        -- Multiple source of Video1
            ├── video2.png         -- Poster of Video2
            ├── video2.mp4         -- Multiple source of Video2
            └── video3.png         -- Poster of Video3

##  Using MediaInfo, ffmpeg without installing it inside the hosting system
I assume you have a x86_64 system. You can check by running the uname command
```
# uname -a
Linux debian-dev 3.2.0-4-amd64 #1 SMP Debian 3.2.51-1 x86_64 GNU/Linux
```

I created zip by extracting the rpm from the CentOS6 version of MediaInfo and uploaded in the GitHub Wiki.
https://github.com/xbgmsharp/piwigo-videojs/wiki/mediainfo-0.7.67.zip
```
# zip -r mediainfo-0.7.67.zip usr/*
  adding: usr/bin/ (stored 0%)
  adding: usr/bin/mediainfo (deflated 65%)
  adding: usr/lib64/ (stored 0%)
  adding: usr/lib64/libzen.so.0 (deflated 61%)
  adding: usr/lib64/libmediainfo.so.0.0.0 (deflated 59%)
  adding: usr/lib64/libzen.so.0.0.0 (deflated 61%)
  adding: usr/lib64/libmediainfo.so.0 (deflated 59%)
  adding: usr/share/ (stored 0%)
  adding: usr/share/doc/ (stored 0%)
  adding: usr/share/doc/libmediainfo0-0.7.67/ (stored 0%)
  adding: usr/share/doc/libmediainfo0-0.7.67/ReadMe.txt (deflated 51%)
  adding: usr/share/doc/libmediainfo0-0.7.67/License.html (deflated 56%)
  adding: usr/share/doc/libmediainfo0-0.7.67/History.txt (deflated 66%)
  adding: usr/share/doc/mediainfo-0.7.67/ (stored 0%)
  adding: usr/share/doc/mediainfo-0.7.67/History_CLI.txt (deflated 66%)
  adding: usr/share/doc/mediainfo-0.7.67/ReadMe_CLI_Linux.txt (deflated 40%)
  adding: usr/share/doc/mediainfo-0.7.67/License.html (deflated 55%)
  adding: usr/share/doc/libzen0-0.4.29/ (stored 0%)
  adding: usr/share/doc/libzen0-0.4.29/ReadMe.txt (deflated 21%)
  adding: usr/share/doc/libzen0-0.4.29/History.txt (deflated 62%)
  adding: usr/share/doc/libzen0-0.4.29/License.txt (deflated 46%)
```

To extract it run unzip command or upload all file to your server.
```
# unzip mediainfo-0.7.67.zip
```

You need after to ensure have all dependencies using the ldd command.
```
# ldd usr/bin/mediainfo
        linux-vdso.so.1 =>  (0x00007fffe29ff000)
        libmediainfo.so.0 => /usr/lib/libmediainfo.so.0 (0x00007f4777b0c000)
        libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f47778f5000)
        libzen.so.0 => /usr/lib/libzen.so.0 (0x00007f47776b1000)
        libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f4777495000)
        libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f477718e000)
        libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f4776f0b000)
        libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f4776cf5000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f477696b000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f47781d8000)
# ldd usr/lib64/libzen.so.0
        linux-vdso.so.1 =>  (0x00007fff2cfcf000)
        libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007fed5af77000)
        libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007fed5ac70000)
        libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007fed5a9ed000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fed5a663000)
        libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007fed5a44d000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fed5b3de000)
# ldd usr/lib64/libmediainfo.so.0
        linux-vdso.so.1 =>  (0x00007fff735ff000)
        libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f0cd032f000)
        libzen.so.0 => /usr/lib/libzen.so.0 (0x00007f0cd00ec000)
        libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f0ccfecf000)
        libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f0ccfbc8000)
        libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f0ccf946000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f0ccf5bb000)
        libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f0ccf3a5000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f0cd0c0c000)
```

If you're using bash, you could invoke mediainfo this way using:
```
LD_LIBRARY_PATH=.:$LD_LIBRARY_PATH  usr/bin/mediainfo
```
If it works on shell, then you can modify the 'piwigo-videojs/include/mediainfo.php' file.
https://github.com/xbgmsharp/piwigo-videojs/blob/master/include/mediainfo.php#L30

Regarding ffmpeg has way more dependency so not sure it is worth it.
```
# ldd /usr/bin/ffmpeg | wc -l
77
```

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

## Batch Manager

The plugin support the 'Batch Manager' feature from piwigo.
It work in 'global mode' as well as 'single mode'.

## Photo Edit

The plugin support the 'Photo Edit' feature from Piwigo. It show all (useful) metadata of the video as well as poster video source and thumbnail related to Piwigo integration.
![Sample VideoJS photo edit](https://github.com/xbgmsharp/piwigo-videojs/wiki/Piwigo_VideoJS_photo_edit.png)

## Translation

You can help by translating the plugin in your language. It is available via the [translate tool](http://piwigo.org/translate/project.php?project=piwigo_videojs) from Piwigo

## Support
To get support, please create new [issue](https://github.com/xbgmsharp/piwigo-videojs/issues)

Help me improve the plugin, rate my [plugin](http://piwigo.org/ext/extension_view.php?eid=610), and if possible please send a greeting message to me ;)

