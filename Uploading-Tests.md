# Uploading Tests

This page explains how to upload tests to Code Cov after making a commit to the main branch.

Prerequisites:
* Android Studio
* Booted **Android Emulator** 
* Unix Terminal open to the root directory of the project. (sorry Windows Users)

1. In Android Studio, click "Run Anything" or press ctrl twice.
2. Type `./gradlew connectedCheck` to run the tests on your emulator or connected device.
3. If all the tests pass, push to main and go to 4, else, fix your bugs and go to 1.
4. Run `./codecov.sh` in your Terminal. To obtain this secret bash file, contact Jordan.