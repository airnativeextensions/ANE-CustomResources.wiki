

## java.io.IOException: Operation not supported

During the Android build you encounter an `Operation not supported` error like the below:

```
[exec] FAILURE: Build failed with an exception.
[exec] 
[exec] * What went wrong:
[exec] java.io.IOException: Operation not supported
[exec] > Operation not supported
```

**Ensure your working files are on a local volume and not an SMB or AFP volume.**

This is due to the following error:

https://bugs.openjdk.java.net/browse/JDK-8167023

> When trying to lock a file that is on a SMB or an AFP network filesystem, FileChannel.tryLock() throws an IOException with the message "Operation not supported" .



