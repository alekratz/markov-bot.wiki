Building the project requires the following:
* Java 1.7
* Gradle 2.9 or greater
* A Kotlin compiler, at least version 1.0.5. The standard library is listed as a dependency.

Everything else is automatically fetched by gradle.

## Building and Running

1. Run `git clone https://github.com/alekratz/markov-bot` to get the most recent stable version.
2. Optionally, check out a development branch.
3. Navigate to that directory, and run `gradle fatJar`. This will compile the project and create a new jarfile, complete with dependencies, in `build/libs/markov-bot-<VERSION>-SNAPSHOT.jar`.
4. To run, you can execute `java -jar build/libs/markov-bot-<VERSION>-SNAPSHOT.jar` or `gradle run`.

That's all. You can move forward to the [[basic startup]] page.