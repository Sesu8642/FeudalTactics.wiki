0. recommended: update the JRE version in lwjgl3/build.gradle 
1. make sure all the information in the repository is complete up-to date
   1. tutorial
   1. screenshots & graphics
   1. license information
1. write a changelog for the new version
1. bump the version
   1. projectVersion name in gradle.properties
   1. versionCode and versionName in android/build.gradle
1. add release info to appstream/de.sesu8642.feudaltactics.appdata.xml
1. Make sure to push all the changes
1. place the signing information in the signing directory (see signing/note.txt for instructions)
1. run build_release.sh
   1. the release artifacts land in the release directory
1. do a basic check that all binaries at least start
1. tag the release
1. upload the release artifacts to GitHub and Google Play
1. Verify that the download links at Itch.io work
1. publish the changelog on Itch.io and Matrix
1. if changed, update the screenshots and graphics in the stores
1. merge the Update-Commit in the Flathub repo
1. check whether the F-Droid build completes successfully