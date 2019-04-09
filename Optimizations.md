## Image File Type

Testophobia currently supports PNG and JPEG image formats.  PNG is the default, and is a lossless image format. 
 However, when storage or I/O is a concern, you can opt to use JPEG instead, but be aware, since it a lossy format, you'll need to lean heavily on the `threshold` configuration, which controls how strict the image comparison will be.  By finding the right combination of the threshold/quality/scale configs, you can potentially shrink your golden images down considerably, and still catch small differences.  

## Image Scaling

Since golden images need to be stored for later validation, Testophobia has an optional config value to _scale_ the
images upon generation.  By scaling the images, you can greatly reduce the file size of the images.  However, the more
the images are scaled, the greater the chance that differences may be too small to detect. This will require
experimentation and YMMV.

## Clip Regions

TODO

## Delay Modifier

TODO

## Page Load Max

By default, when navigating pages, Testophobia will wait until _networkidle_ to begin executing tests.  Depending on your page/app, there may be network activity that is not related to rendering. In that case, you may be able to save significant time by using the `pageLoadMax` config value, which allows you to override this behavior and set an explicit time (in millis) for Testophobia to wait before assuming the page load is done and ready for testing.