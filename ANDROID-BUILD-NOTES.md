Whenever code is pushed to master, a job at https://travis-ci.org/gubatron/frostwire-jlibtorrent will be started.

On success, the .so binaries are sent to an S3 bucket.

FrostWire for android only needs the java .jar and the android-arm jar (armeabi-v7a) and the android-x86 (x86)

The "java" .jar contains all the .class files that wrap our JNI calls.

The other .jar is a compressed .so file with a folder structure like this:
`lib/<arch>/libjlibtorrent-W.X.Y.Z.so`

e.g:

`jlibtorrent-android-x86-1.2.0.16.jar` -> `lib/x86/libjlibtorrent-1.2.0.16.so`

`jlibtorrent-android-arm-1.2.0.16.jar` -> `lib/armeabi-v7a/libjlibtorrent-1.2.0.16.so`