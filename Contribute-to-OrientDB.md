## Pushing into main repository
If you'd like to contribute to OrientDB with a patch follow the following steps:
* apply your changes,
* test that Test Suite hasn't been broken. Execute both commands:
 * ant clean test
 * mvn clean test
* if all the tests pass then do a *Pull Request* on GitHub and write a comment about the change

## Code formatting
You can find eclipse java formatter config file here: [_base/ide/eclipse-formatter.xml](https://github.com/orientechnologies/orientdb/blob/master/_base/ide/eclipse-formatter.xml)

If you use IntelliJ IDEA you can install [this](http://plugins.jetbrains.com/plugin/?id=6546) plugin and use formatter profile mentioned above.