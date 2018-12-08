### General Purpose
* `help` - prints CUBA CLI help.
* `version` - prints current CUBA CLI version,
* `cd` - changes the current directory, if specified. Otherwise, prints the current one,
* `exit` - exits CUBA CLI.
### Project Setup and Global Settings
* `enable-premium-repo` - adds premium CUBA [repository](https://doc.cuba-platform.com/manual-latest/access_to_repo.html) to projects build script.
* `create-app` - guides through the required steps to create a new CUBA project:
    * `project name`,
    * `namespace`,
    * `root package`,
    * `platform version`
    * and a `database` used in the project. 
 The project will contain **global** (accessible from both core and web modules), **core** (server side layer for business logic) and **web** (server side layer for screen controllers and other GUI logic) modules.
* `create-polymer-module` - adds a [new client](https://doc.cuba-platform.com/manual-latest/polymer_ui.html) to the application, based on the Polymer library developed by Google. It modifies `settings.gradle` and [build.gradle](https://doc.cuba-platform.com/manual-latest/build.gradle.html) by adding the configuration and tasks for the new module. It also creates files of required image resources and generates login, menu, and other useful web-components for your Polymer front-end application.
* `extend-theme` - generates a [theme](https://doc.cuba-platform.com/manual-latest/web_theme.html) extension, i.e., a special structure of folders under the `modules/web` directory, a few images to brand the application (login icon, menu icon and favicon) and a few SCSS files, where you can modify the default scheme. It also adds the `webThemesModule` module and its configuration to the `settings.gradle` and `build.gradle` files. Finally, this command adds the `deployThemes` gradle task to be able to see changes without server restart.
* `add-component` - plugs an existing application [component](https://doc.cuba-platform.com/manual-latest/app_components.html) into your application. It adds a new line into the dependencies block of your `build.gradle` and modifies `web.xml` of the web module adding the main package of the application component to the appComponents context parameter.
### Domain Modeling
* `create-entity` - generates a stub for JPA [entity](https://doc.cuba-platform.com/manual-latest/base_entity_classes.html) and its DDL [script](https://doc.cuba-platform.com/manual-latest/db_update_in_dev.html). This entity will be also registered in [persistence.xml](https://doc.cuba-platform.com/manual-latest/persistence.xml.html) or [metadata.xml](https://doc.cuba-platform.com/manual-latest/metadata.xml.html), depending on the entity type - if it is persistent or not. Finally, CLI will generate a [message pack](https://doc.cuba-platform.com/manual-latest/message_packs.html) to provide localizations for entity attributes.
* `create-enumeration` - generates an [Enum](https://doc.cuba-platform.com/manual-latest/enum_attributes.html) implementing the `EnumClass` interface, its fields with localization messages and a useful `fromId()` method.
### Business Logic
* `create-entity-listener` - scaffolds a Spring component implementing [Entity Listeners](https://doc.cuba-platform.com/manual-latest/entity_listeners.html) interfaces and declares it in the corresponding `Entity` class. Such listeners are hooked when an entity changes its state.
* `create-service` - scaffolds a [service interface](https://doc.cuba-platform.com/manual-latest/services.html) in the **global** module and its implementation in **core**. To be usable from the **web** module it gets registered in the `WebRemoteProxyBeanCreator` bean definition in `web-spring.xml`.
* `create-bean` - simply generates a Spring [component](https://doc.cuba-platform.com/manual-latest/managed_beans.html).
* `create-config` - scaffolds a stub for a CUBA [configuration interface](https://doc.cuba-platform.com/manual-latest/config_interfaces.html) in the specified module with the specified source type (System, DB or App). 
### User Interface
* `create-screen` - scaffolds a GUI [screen](https://doc.cuba-platform.com/manual-latest/screens.html). The command supports creating:
    * [new browse screen](https://doc.cuba-platform.com/manual-latest/screen_lookup.html) - a screen with a list of entities, CRUD actions over them and a filter,
    * [new edit screen](https://doc.cuba-platform.com/manual-latest/screen_edit.html) - a screen for creating or editing a single entity.
    * [new blank screen](https://doc.cuba-platform.com/manual-latest/screen_simple.html),
    * [extend login and main screens](https://doc.cuba-platform.com/manual-latest/main_window_layout.html),
    The command scaffolds XML screen [descriptor](https://doc.cuba-platform.com/manual-latest/screen_xml.html) and its Java [controller](https://doc.cuba-platform.com/manual-latest/screen_controller.html) with its localization message pack. Optionally, it can also add a screen to the [main menu](https://doc.cuba-platform.com/manual-latest/gui_AppMenu.html).
### Misc
* `change-modules-prefix` - changes modules prefix (see below).
* `create-app-component-xml` - turns your CUBA application to be embeddable (pluggable) into another CUBA application. This command generates the [app-component.xml](https://doc.cuba-platform.com/manual-latest/app-component.xml.html) file that defines the dependencies on other components, describes the existing application modules, generated artifacts and exposed application properties. While running the command it will prompt to change your current [module prefix](https://doc.cuba-platform.com/manual-latest/app_components_dev.html) to a unique one in order to avoid conflicts. If you change the prefix it will also adjust `settings.gradle` and `build.gradle` files.
* `create-update-script` - creates an SQL [update script](https://doc.cuba-platform.com/manual-latest/db_scripts.html) file, meeting CUBA conventions for its place and name. CUBA Platform includes the mechanism of applying update scripts on application start. These scripts should be executed in the historical order, from oldest to newest. To ensure such ordering update scripts should be placed under the `modules/core/db/update/{USED DATABASE}/{yy}/` directory and named as `{yyMMdd}-{INCREMENT}-{SCRIPT NAME}.sql`.
* `use-template` - generates project files from velocity templates, defined by a developer. Templating mechanism allows extending CLI command set declaratively and without compilation.
* `create-task` - Gradle tasks creation commands. It lets you setup [WAR](https://doc.cuba-platform.com/manual-latest/build.gradle_buildWar.html) and [UberJAR](https://doc.cuba-platform.com/manual-latest/build.gradle_buildUberJar.html) [deployment options](https://doc.cuba-platform.com/manual-latest/deployment_variants.html).