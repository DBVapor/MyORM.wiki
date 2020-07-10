# Extend

In this page, you will learn how to write a extend to make MyOrm supports more database.

## Create extend project

Open IDEA, create a common Java project, add Maven as project dependency management tool.

![project](./image/extend-create-extend-project.png)

Add this project to your project as a dependency, more detail please see [here](./Install)

## Extend from  database Layer

Create a class, name as database type name, extends from DatabaseLayer class, implements construction method and method `getConnection()`. You need to write your code to get your database connection with information stores in `DatabaseConnectionEntity` object `databaseConnectionEntity`. You can get:

```java
public DatabaseTypeEnum type;
public Class extendType;
public String host;
public String username;
public String password;
public String openDatabase;
public String serverTimezone;
```

Here is a sample:

```java
public class MyDatabaseClass extends DatabaseLayer {
    public ExtendSample(DatabaseConnectionEntity databaseConnectionEntity) {
        super(databaseConnectionEntity);
    }

    @Override
    public Connection getConnection() {
        Connection connection = null;
        // put some statements to get connection
        return connection;
    }
}
```

The meaning of this value has been written [here](./Define#Database). After finishing write database class, you can build your project and pack it to a jar file or upload to remote repository such as `https://mvnrepository.com/` or Github Package.

## Load your extend class

You can add your extend jar to your other project. When you define a database class, you can use:

```java
@OrmDatabase(DatabaseTypeEnum.EXTEND,MyDatabaseClass.class)
```

The first parameter means you use extend database rather than inside database, the second parameter tells MyOrm where the extend database class is.