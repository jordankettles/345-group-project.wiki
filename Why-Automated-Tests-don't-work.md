## Why do Automated Tests not work in our GitHub workflow?

When our GitHub actions workflow uses the Android Emulator Runner GitHub action, the action creates an android emulator to run instrumented tests on. The heap size of this emulator is only 16MB, and is too small to power our app.

Currently, there is no way to increase the heap size within the configuration of the runner, so our two options are to create a custom runner based on the Android Emulator Runner, or run the tests locally using emulators on our machines / real devices and upload the those tests to Code Coverage manually. 

Considering the time and effort costs of each option, we have decided with option 2 for our project.


### [Uploading Tests (manually)](https://github.com/jordankettles/345-group-project/wiki/Uploading-Tests)