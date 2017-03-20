### 1. Before
* Get code and resources on master release ready (note: update whatsnew)
* Tag and publish a new release (this is needed to update the versionName and versionCode correctly)

### 2. Build
Run the `publish` Bitrise workflow on `master`. This will:
 * create a signed apk of the MapboxAndroidDemo module
 * upload it to Google Play Beta channel

### 3. Test
Test the build through the Google Play Beta channel

### 3. Publish
Login in to Android Developer Console, navigate to APK section of Beta Channel and click `promote to production`.