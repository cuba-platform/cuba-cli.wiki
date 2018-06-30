We use IntelliJ Idea IDE for development. Just import the project as Gradle project.

In order to build and run cuba-cli from IDE use the following steps:

1. Clone CUBA CLI project to your workspace.
2. In Idea choose File -> Open, specify cloned project `build.gradle` file. Click `Open as Project`, `OK`.
3. Navigate to `src/main/kotlin/com/haulmont/cuba/cli/EntryPoint.kt`
4. Right click on file, choose `Create 'com.haulmont.cuba.cli.EntryPointKt' run configuration`.
5. Open created configuration.
6. In ```VM options field``` add ```--patch-module com.haulmont.cuba.cli=./out/production/resources```.
7. Now, you can launch CLI.