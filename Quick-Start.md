This section describes the process of creating an application using CUBA CLI.

Make sure that the necessary software is already installed and set up on your computer, see [Installation](Installation).

### 1. CUBA CLI basics

CUBA CLI is a tool for CUBA Platform projects scaffolding. CLI can work in two modes: shell mode and single command mode. 

### 2. Creating a project

1. Open a terminal and start CUBA CLI.

 ![Start CUBA CLI](./screenshots/1_cuba-cli.png)

2. Input command `create-app`. You can use tab auto-completion.

 ![Start CUBA CLI](./screenshots/2_cuba-cli.png)

3. CLI will ask you questions about the project. If a question implies default answer, you can press enter to accept it. You will be asked the following questions:
* **Project name** – the project name. For sample projects CLI generates random names that can be selected by default.
* **Project namespace** – the namespace which will be used as a prefix for entity names and database tables. The namespace can consist of Latin letters only and should be as short as possible.
* **Platform version** – the platform version used in the project. The platform artifacts will be automatically downloaded from the repository on project build. Choose `6.9.2`.
* **Root package** – the root package of Java classes.
* **Database** – the SQL database to use. Choose `HSQLDB`.

 ![Start CUBA CLI](./screenshots/3_create-app.png)

4. The empty project will be created in a new folder in the current directory.

 ![Start CUBA CLI](./screenshots/4_create-app.png)

5. Close CLI or open new terminal window and navigate to the project folder. Run `./gradlew assemble`

 ![Start CUBA CLI](./screenshots/5_gradlew-assemble.png)
 ![Start CUBA CLI](./screenshots/6_gradlew-assemble.png)

6. Run `./gradlew startDb` to start the local HyperSQL server.

 ![Start CUBA CLI](./screenshots/7_gradlew-startDb.png)

7. Run `./gradlew createDb` to create a database.

 ![Start CUBA CLI](./screenshots/8_gradlew-createDb.png)
 ![Start CUBA CLI](./screenshots/9_gradlew-createDb.png)

8. Run `./gradlew setupTomcat deploy start`.

 ![Start CUBA CLI](./screenshots/10_gradlew-start.png)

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
3. Enter `entity`. You will be asked the following questions:
* **Entity name** – entity class name. Enter `Customer`.
* **Package name** – entity class package name. Accept default.
* **Entity type** – entity may be Persistent, Persistent embedded or Not Persistent. Choose Persistent to make the entity able to be saved in the database.
 ![Start CUBA CLI](./screenshots/11_cuba-cli_entity.png)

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

6. Now let's add the new column to the SQL create and update script.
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

You can read more about create and update scripts on [official documentation](https://doc.cuba-platform.com/manual-latest/db_scripts.html).

7. Run `./gradlew updateDb` to create the table for the `Customer` entity.

### 5. Creating standard screens

1. In the terminal navigate to project directory.
2. Start CUBA CLI.
3. Enter `screen browse` to create the [Browse screen](https://doc.cuba-platform.com/manual-latest/screen_lookup.html). You will be asked the following questions:
* **Choose entity** – select `Customer`.
* **Package name** – the screens package name. Accept default.
* **Screen id** - the identifier of the screen in [web-screens.xml](https://doc.cuba-platform.com/manual-latest/screens.xml.html) file. Accept default.
* **Descriptor name** - the name of the [XML-descriptor](https://doc.cuba-platform.com/manual-latest/screen_xml.html) file. Accept default.
* **Controller name** - the name of the [screen controller](https://doc.cuba-platform.com/manual-latest/screen_controller.html) file. Accept default.

 ![Create entity browser](./screenshots/13_screen-browse.png)
 
 4. Enter `screen edit` and repeat the steps above tp create the [Edit screen](https://doc.cuba-platform.com/manual-latest/screen_edit.html) for the `Customer` entity.
 
  ![Create entity editor](./screenshots/14_screen-edit.png)
  
The created standard screens have been created in the **web** module package.