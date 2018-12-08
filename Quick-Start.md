This section describes the process of creating an application using CUBA CLI.

Make sure that the necessary software is already installed and set up on your computer, see [Installation](Installation).

### 1. CUBA CLI basics

CUBA CLI is a tool for CUBA Platform projects scaffolding. CLI can work in two modes: shell mode and single command mode. 

### 2. Creating a project

1. Open a terminal and start CUBA CLI.

```properties
cuba-cli
```

 ![Start CUBA CLI](./screenshots/1_cuba-cli.png)

2. Input command `create-app`. You can use TAB auto-completion.

```properties
create-app
```

 ![Create app](screenshots/2_create-app.png)

3. CLI will ask you questions about the project. If a question implies default answer, you can press enter to accept it. You will be asked the following questions:

* **Repository to be used in the project** - binary artifacts repository URL. The artifacts that the project depends on are loaded from the repository when that project is built.
* **Project name** – the project name. For sample projects CLI generates random names that can be selected by default.
* **Project namespace** – the namespace which will be used as a prefix for entity names and database tables. The namespace can consist of Latin letters only and should be as short as possible.
* **Root package** – the root package of Java classes.
* **Platform version** – the platform version used in the project. The platform artifacts will be automatically downloaded from the repository on project build. Choose the latest.
* **Database** – the SQL database to use. Choose `HSQLDB`.

 ![Setup project settings](screenshots/3_create-app_project-settings.png)

4. The empty project will be created in a new folder in the current directory.

 ![New project](screenshots/4_app-created.png)

5. Close CLI or open new terminal window and navigate to the project folder. Run `./gradlew assemble`

```properties
./gradlew assemble
```

 ![Assemble](./screenshots/5_gradlew-assemble.png)

6. Run `./gradlew startDb` to start the local HyperSQL server.

```properties
./gradlew startDb
```

7. Run `./gradlew createDb` to create a database.

```properties
./gradlew createDb
```

 ![Scripts executed](./screenshots/6_gradlew-createdb.png)

8. Start the locat Tomcat server by running `./gradlew setupTomcat deploy start`.

```properties
gradlew setupTomcat deploy start
```

 ![Start Tomcat](./screenshots/7_gradlew-start.png)

9. In your browser go to http://localhost:8080/app

The username and password are admin / admin.

### 3. Importing project into IDE

1. Open IntelliJ IDEA
2. File -> Open, navigate to project directory, choose `build.gradle`, press `OK`.
3. In Gradle settings choose `Use gradle 'wrapper' task configuration`.
4. Press `OK`.

### 4. Creating entities

1. In the terminal navigate to project directory.
2. Start CUBA CLI.
3. Enter `create-entity`. You will be asked the following questions:
* **Entity name** – entity class name. Enter `Customer`.
* **Package name** – entity class package name. Accept default.
* **Entity type** – entity may be Persistent, Persistent embedded or Not Persistent. Choose Persistent to make the entity able to be saved in the database.

```properties
create-entity
```

 ![Start CUBA CLI](./screenshots/8_create-entity.png)

5. Let's add some fields. Open the created class in your IDE.
Add the following field and methods:

```java
@Column(name = "NAME")
protected String name;

public void setName(String name) {
    this.name = name;
}

public String getName() {
    return name;
}
```

6. Now let's add the new column to the SQL create and update scripts.
Open the generated `{yymmdd}-createCustomer.sql` update script in the `modules/core/db/update/hsql/{yy}/` folder and add the `NAME` column to it:

```sql
-- begin SALES_CUSTOMER
create table DEMO_CUSTOMER (
    ID varchar(36) not null,
    CREATE_TS timestamp,
    CREATED_BY varchar(50),
    VERSION integer,
    UPDATE_TS timestamp,
    UPDATED_BY varchar(50),
    DELETE_TS timestamp,
    DELETED_BY varchar(50),
    --  add your columns here
    NAME varchar(255),
    --
    primary key (ID)
)^
-- end SALES_CUSTOMER
```

Add the new column to the generated `10.created-db.sql` create script, too.

See the [CUBA Platform documentation](https://doc.cuba-platform.com/manual-latest/db_scripts.html) to learn more about create and update scripts.

7. Run `./gradlew updateDb` to create the table for the `Customer` entity.

```properties
gradlew updateDb
```

### 5. Creating standard screens

1. In the terminal navigate to project directory.
2. Start CUBA CLI.
3. Enter `create-screen` 
4. Select **Create new browse screen** to create the [Browse screen](https://doc.cuba-platform.com/manual-latest/screen_lookup.html). You will be asked the following questions:
* **Choose entity** – select `Customer`.
* **Package name** – the screens package name. Accept default.
* **Screen id** - the identifier of the screen in [web-screens.xml](https://doc.cuba-platform.com/manual-latest/screens.xml.html) file. Accept default.
* **Descriptor name** - the name of the [XML-descriptor](https://doc.cuba-platform.com/manual-latest/screen_xml.html) file. Accept default.
* **Controller name** - the name of the [screen controller](https://doc.cuba-platform.com/manual-latest/screen_controller.html) file. Accept default.

 ![Create entity browser](screenshots/10_create-screen_browse.png)
 
 4. Enter `create-screen`again, select **Create new edit screen** and repeat the steps above to create the [Edit screen](https://doc.cuba-platform.com/manual-latest/screen_edit.html) for the `Customer` entity.
 
  ![Create entity editor](./screenshots/11_create-screen_edit.png)
  
The created standard screens have been created in the **web** module package.