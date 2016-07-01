### 1. Create a release branch
* Create the release branch (eg `4.1.0-release`), from the master branch
* The following code changes happen in the branch:
    * In the app `build.gradle` bump the `versionCode` number up by one
    * Change the `versionName` to match the Android SDK, in the example it'd be `4.1.0`

### 2. Create a signed APK
Follow these steps:
* In Android Studio goto `Build > Generate Signed APK`
* Make sure the correct module is selected, should be `MapboxAndroidDemo`
* For `Key store path` look for the `.keystore` file located in the repo and select it.
* `Key store password` and `key password` can be found in [meldium](meldium.com). Login and search "mapbox_demo".
* Lastly, the key alias is "mapbox_demo"
* Click next and make sure you're building for release and click finish.

*Important to test the signed APK on a device beforehand to ensure everything went well*

### 3. Publish on Google Play
* Goto [Google Developer Console](https://play.google.com/apps/publish/) and select the Mapbox Android Demo app.
* Select `APK` in the left sidebar and under the Production tab, click "Upload new APK to Production".
* Drag and drop the signed APK and wait for it to load.
* Write a brief summary of what has changed in the version and check that everything looks correct.
* Click "Publish to Play Store".
* Wait a few hours and check that the update was successful.

### 4. Merge branch and tag
* Merge the release branch you created in step one above and delete branch.
* in terminal, switch to `master` branch and `git pull`.
* `git log` to see which commit you are currently on (Make sure it matches the release branch).
* Use `git tag -a 4.1.0 -m "Released Version 4.1.0 on 29-June_2016"`, -a flag is the tag name and -m is the message.
* Lastly, use `git push origin --tags` to push the tag to github.