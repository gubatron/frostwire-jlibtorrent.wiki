Whenever code is pushed to master, a job at https://travis-ci.org/gubatron/frostwire-jlibtorrent will be started.

On success, the .so binaries are sent to an S3 bucket.

FrostWire for android only needs the java .jar and the android-arm jar (armeabi-v7a) and the android-x86 (x86)

The "java" .jar contains all the .class files that wrap our JNI calls.

The other .jar is a compressed .so file with a folder structure like this:
`lib/<arch>/libjlibtorrent-W.X.Y.Z.so`

e.g:

`jlibtorrent-android-x86-1.2.0.16.jar` -> `lib/x86/libjlibtorrent-1.2.0.16.so`

`jlibtorrent-android-arm-1.2.0.16.jar` -> `lib/armeabi-v7a/libjlibtorrent-1.2.0.16.so`

Download latest [`armeabi-v7a/libjlibtorrent.so`](https://s3.amazonaws.com/gubatron-jlibtorrent/release/android/armeabi-v7a/libjlibtorrent.so)

Download latest [`armeabi-v7a/libjlibtorrent.so.debug`](https://s3.amazonaws.com/gubatron-jlibtorrent/release/android/armeabi-v7a/libjlibtorrent.so.debug)

Download latest [`x86/libjlibtorrent.so`](https://s3.amazonaws.com/gubatron-jlibtorrent/release/android/x86/libjlibtorrent.so)

Latest [`x86/libjlibtorrent.so.debug`](https://s3.amazonaws.com/gubatron-jlibtorrent/release/android/x86/libjlibtorrent.so.debug)


# TODO
 - Make a script that builds the java .jar and downloads the .so's and creates the .jars for a release. (Looks like this is handled by build.gradle tasks already)
 - Upload the .jars to frostwire/frostwire-jlibtorrent releases
 - Update `jlibtorrent_github_release_description` local script to not link to maven anymore
 - Change build.gradle not to use maven anymore or somehow get maven central to work with my account
 - Maybe I already have powers to upload to sonatype using the deploy tasks in build.gradle 