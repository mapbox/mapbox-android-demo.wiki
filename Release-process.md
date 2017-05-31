### 1. Before

* Like for every new feature/fix, open a new branch and PR.
* Before merging, make sure you update the `whatsnew/whatsnew-en-US` file.
* Once the PR has been reviewed and merged, tag and publish a new release (this is needed to update the `versionName` and `versionCode` correctly). You can do that [here](https://github.com/mapbox/mapbox-android-demo/releases).

### 2. Build

Pulling in Transifex translations:
- [Download the client](https://docs.transifex.com/client/installing-the-client)
- Run `tx pull -a` at any time to fetch new Transifex string translations and check them into this repository.

Run the `publish` Bitrise workflow on `master`. This will:
 * create a signed apk of the MapboxAndroidDemo module
 * upload it to Google Play Beta channel

### 3. Test

Test the build through the Google Play Beta channel

### 4. Publish

Login in to Android Developer Console, navigate to APK section of Beta Channel and click `promote to production`.