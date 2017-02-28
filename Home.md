### Pulling ja-micro dependency

Ja-micro is available on bintray so that you can simply pull it in as a dependency.  Please see [https://bintray.com/sixt/ja-micro/ja-micro](https://bintray.com/sixt/ja-micro/ja-micro).
Ja-micro uses semantic versioning. Therefore, you should be safe to include ja-micro as a dynamic dependency if you are using gradle. For example, add this to your build.gradle dependencies closure: `compile 'com.sixt.service:ja-micro:3.0.+'` This will pull in the latest patch version automatically.

Introduction video
[![Introduction video](https://img.youtube.com/vi/evyAX7vLF9Q/0.jpg)](https://www.youtube.com/watch?v=evyAX7vLF9Q)
https://youtu.be/evyAX7vLF9Q

### Releasing new versions
(For official maintainers only)
* Do a complete build, including SIT `./gradlew clean build test-service:sIT`
* Bump gradle.properties as appropriate (following semantic versioning concept)
* Ensure all files are committed
* Tag the build like this: `git tag -a -m "3.0.16" 3.0.16`
* Push the commit and tags together: `git push --follow-tags`
* Watch the travis-ci build page [https://travis-ci.org/Sixt/ja-micro](https://travis-ci.org/Sixt/ja-micro)

