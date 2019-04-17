How to build the project by making a new jar:
- Need to do this to test your code changes in 'prod'
- (manually delete old jar?) <-- not sure if you need this part or if 
it naturally overrides
- `cd app/`
- `gradle clean`
- `gradle jar` <--calls jar() function from settings.gradle
- wait for a minute, then check `build/libs` dir

How to run program:
- `cd app/`
- `gradle -q run`

How to test .plist:
- `launchctl unload /Users/ty/src/gitlab/drive-api-testing/config/com.sleep.plist`
- `launchctl load /Users/ty/src/gitlab/drive-api-testing/config/com.sleep.plist`