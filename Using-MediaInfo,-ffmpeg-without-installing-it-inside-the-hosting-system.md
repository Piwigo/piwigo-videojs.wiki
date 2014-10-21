##  Using MediaInfo, ffmpeg without installing it inside the hosting system

VideoJS in the automatic mode require FFMPEG and MediaInfo to be install.
The reason is simple, there is no PHP library to manipulate H264 video file.

MediaInfo, You import all metadata manually by editing the table via PHPMyAdmin for example or any SQl tools.

FFMPEG, You generate the thumbnail and poster on your system and upload them to you galleries.

The command used to generate get the correct are on the [wiki](https://github.com/xbgmsharp/piwigo-videojs/wiki/Synchronize#requirement)

Now if you want to use automatic mode, here are a few question to guide you in the process.

Do you have root access?
If so install the program as describe in the [wiki](https://github.com/xbgmsharp/piwigo-videojs/wiki#requirement)

If not, Which distribution? Debian/CentOs, eg: lsb_realease -a
Which architecture?  32/64, eg: uname -a

Then you can read below to give you though the manual install. It is for advanced Linux users.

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


If you this this message:
```
Warning: system() has been disabled for security reasons in /var/www/web86/html/piwigo/plugins/piwigo-videojs/admin/admin_sync.php on line 87

Warning: system() has been disabled for security reasons in /var/www/web86/html/piwigo/plugins/piwigo-videojs/admin/admin_sync.php on line 103

Warning: system() has been disabled for security reasons in /var/www/web86/html/piwigo/plugins/piwigo-videojs/include/function_dependencies.php on line 50
```

Then you have no other choice to do a manual sync.
This mean you need to create the poster yourself and upload then in the pwg_representative of the album.
Then do a PWG sync and you will be able to play your video.
