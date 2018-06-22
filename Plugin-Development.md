CUBA CLI has some extension points, allowing you to create your own plugin with your commands.

Lets create simple CUBA CLI plugin that will be 'do something very important'.

### Prerequirements

JDK 10 installed on you computer.

Gradle 4.7+

Clone CUBA CLI sources and install it to you local m2 repository using `.gradlew install` command.

# Plugin basics

### Plugin loading

The main extension point for CUBA CLI is ```com.haulmont.cuba.cli.CliPlugin``` interface. To make CLI able to load your plugin you should implement this interface. CLI will load it with the ```ServiceLoader``` and register in Guava event bus. Also module-info.java should declare that it provides CliPlugin with your implementation.

### CLI lifecycle

CLI may be started in two modes.
* ```SHELL``` is an interactive mode, when cli takes user command, evaluate it and waiting for next command.
* ```SINGLE_COMMAND``` is mode, that runs only one command, that user specified in command line parameters.
Plugin can get current mode from ```InitPluginEvent```.

Lifecycle is served by Guava EventBus. After plugin loading it will be registered in event bus. To subscribe an event simply add void method with single parameter of the event type and mark the method with an annotation ```com.google.common.eventbus.Subscribe```.
Available events are:
* ```com.haulmont.cuba.cli.event.InitPluginEvent```
* ```com.haulmont.cuba.cli.event.BeforeCommandExecutionEvent```
* ```com.haulmont.cuba.cli.event.AfterCommandExecutionEvent```
* ```com.haulmont.cuba.cli.event.ModelRegisteredEvent```
* ```com.haulmont.cuba.cli.event.DestroyPluginEvent```
* ```com.haulmont.cuba.cli.event.ErrorEvent```
After CLI is launched it fires ```InitPluginEvent```, and all subscribed plugins may register their commands. Before CLI is closed it fires ```DestroyEvent```.

### Commands

To create your own command you should create a class for it that implements ```com.haulmont.cuba.cli.commands.CliCommand``` interface. By the way, more convenient would be extending ```com.haulmont.cuba.cli.commands.AbstractCommand``` class or ```com.haulmont.cuba.cli.commands.GeneratorCommand```, if your command will generate some content.
Package of the command should be marked as open in module-info.java.

You can add parameters to command that will be input after command name. To add them simply create corresponding field and mark them with [com.beust.jcommander.Parameter] annotation. You can get more information about command parameters in [JCommander documentation](http://jcommander.org/). To add command description, mark it with ```com.beust.jcommander.Parameters``` annotation and specify ```com.beust.jcommander.Parameters.commandDescription``` value.

To register your command, subscribe your plugin to ```InitPluginEvent```. The event contains special ```CommandsRegistry``` with that you can register your commands and their sub-commands as following:

```kotlin
    @Subscribe
    fun onInit(event: InitPluginEvent) {
        event.commandsRegistry {
            command("command-name", SomeCommand()) {
                command("sub-command-name", SomeSubCommand())
            }
        }
    }
```

### Artifact generation

## 1. Project creation

First of all, lets create new project.

1. Open IntelliJ IDEA, choose ```Create New Project```.
2. Choose java 10 sdk, at ```Additional Libraries and Frameworks``` section check ```Java``` and ```Kotlin (Java)``` options. Press ```Next```, input Group id and Artifact name.
3. Open ```build.gradle``` and paste following code:

```groovy
buildscript {
    ext.kotlin_version = '1.2.31'

    repositories {
        mavenCentral()

        maven {
            credentials {
                username System.getenv('HAULMONT_REPOSITORY_USER') ?: 'cuba'
                password System.getenv('HAULMONT_REPOSITORY_PASSWORD') ?: 'cuba123'
            }
            url System.getenv('HAULMONT_REPOSITORY_URL') ?: 'https://repo.cuba-platform.com/content/groups/work'
        }
    }
    dependencies {
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"
    }
}

group 'com.haulmont' // Specify your group id
version '1.0-SNAPSHOT'

apply plugin: 'java-library'
apply plugin: 'kotlin'

sourceCompatibility = 10
targetCompatibility = 10

repositories {
    mavenCentral()
    mavenLocal()

    maven {
        credentials {
            username System.getenv('HAULMONT_REPOSITORY_USER') ?: 'cuba'
            password System.getenv('HAULMONT_REPOSITORY_PASSWORD') ?: 'cuba123'
        }
        url System.getenv('HAULMONT_REPOSITORY_URL') ?: 'https://repo.cuba-platform.com/content/groups/work'
    }
}

dependencies {
    api "org.jetbrains.kotlin:kotlin-stdlib-jdk8:$kotlin_version"
    api "com.haulmont.cuba.cli:cuba-cli:1.0-SNAPSHOT"
    testCompile group: 'junit', name: 'junit', version: '4.12'
}

[compileKotlin, compileTestKotlin].each {
    it.kotlinOptions.jvmTarget = '1.8'
}

task pluginInstall(dependsOn: jar, type: Copy) {
    inputs.files jar.outputs.files

    jar.outputs.files.each {
        from it
    }

    into System.getProperty("user.home") + "/.haulmont/cli/plugins/"
}
```

Don't forget to specify your group id.

## 2.