* [Development environment](#development-environment)
  * [Environment setup](#environment-setup)
    * [Creating a new Maven project](#creating-a-new-maven-project)
    * [Setting up your Maven Environment](#seting-up-your-maven-environment)
      * [Adding G-Earth to your local Maven repository](#adding-g-earth-to-your-local-maven-repository)
      * [Setting up the `pom` file](#setting-up-the-pom-file)
* [Creating your extension base](#creating-your-extension-base)
  * [Creating a console extension](#creating-a-console-extension)
  * [Creating a GUI extension](#creating-a-gui-extension)
* [Intercepting and/or sending packets](#intercepting-andor-sending-packets)

# Development environment
Any IDE with Java support can be used to create a G-Earth extension using the G-Earth Native Extension framework, for this guide we'll be using IntelliJ.

## Environment setup
### Creating a new Maven project
G-Earth is written as a Maven project, this allows G-Earth and it's extension framework to be used as dependencies in other projects. For this reason it's best to also create your extension as a Maven project.

1. Create a new Maven project with Java 1.8 as the Project JDK (Java 1.8 is recommended since G-Earth itself was also build using Java 1.8)

<img src="https://user-images.githubusercontent.com/74211155/152442638-9268cd74-ae8e-43ae-9ee4-85ff4b1d85d7.png" width=808>

2. Give your project a name, editing the `GroupId`, `ArtifactId` and `Version` is optional

<img src="https://user-images.githubusercontent.com/74211155/152443134-5cebb887-9578-4dce-85f4-ed77f8a8f294.png" width=780>

IntelliJ will generate the following project files for you

<img src="https://user-images.githubusercontent.com/74211155/152443511-60765eb4-343e-485a-8de0-3bb98bc26b31.png" width=155>

***

### Setting up your Maven Environment
#### Adding G-Earth to your local Maven repository
> Note: You only have to do this one time, unless you want to add a new version of G-Earth to the repository.<br>
> If you've already have G-Earth in your local Maven repository you can [skip to the next step](#setting-up-the-pom-file).

1. Copy `G-Earth.jar` into your project at root level, you will find the jar file in the folder where you have G-Earth installed

<img src="https://user-images.githubusercontent.com/74211155/152444565-fe09c191-f774-481f-9678-9bce0d6a541e.png" width=156>

2. Open the Maven side panel in IntelliJ which you will find in the right sidebar and click the <img src="https://user-images.githubusercontent.com/74211155/152445193-1d684b97-6e88-4eb7-b1ee-d52a58681220.png" width=26> icon

<img src="https://user-images.githubusercontent.com/74211155/152444966-60da0179-af4f-458a-a2ec-71aef4790e8e.png" width=384>

3. Copy the following Maven command an paste it into the window that opened after clicking the <img src="https://user-images.githubusercontent.com/74211155/152445193-1d684b97-6e88-4eb7-b1ee-d52a58681220.png" width=26> icon and press enter to run it
```css
mvn install:install-file -Dfile=G-Earth.jar -DgroupId=G-Earth -DartifactId=G-Earth -Dversion=1.5.1 -Dpackaging=jar
```

<img src="https://user-images.githubusercontent.com/74211155/152516639-75c50089-b458-4cff-a551-72b8d0392a0e.png" width=678>

> Note 1: The `mvn` part of the command is already present in the window, make sure not to put it in double<br>
> Note 2: Make sure to change the `-DVersion` value if you happen to be installing another version of the G-Earth.jar

4. Now you can delete the `G-Earth.jar` file from your project

***

#### Setting up the `pom` file
One of the generated files is the `pom.xml` file which should currently contain the following:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>G-Earth.Extensions</groupId>
    <artifactId>TestExtension</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

</project>
```

1. To add G-Earth as a dependency, add the following under the `<properties>...</properties>` part of your `pom` file
```xml
<dependencies>
    <dependency>
        <groupId>G-Earth</groupId>
        <artifactId>G-Earth</artifactId>
        <version>1.5.1</version>
    </dependency>
</dependencies>
```

> Note: If you have a different version of G-Earth [added to your local Maven repository](#adding-g-earth-to-your-local-maven-repository) make sure to change the version in the `<version>...</version>` tag.

You're `pom` file should now look like this:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>G-Earth.Extensions</groupId>
    <artifactId>TestExtension</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>G-Earth</groupId>
            <artifactId>G-Earth</artifactId>
            <version>1.5.1</version>
        </dependency>
    </dependencies>
</project>
```

***

# Creating your extension base
The Native Extension framework allows you to create two types of extensions, console extensions and GUI extensions.

> Note: The next section will focus on the setup of a console extension, if you want to setup a GUI extension [you can jump over this section](#creating-a-gui-extension).

## Creating a console extension
1. Create a new Java class file in the `main/java` folder and name it after your extension, in my case `ExampleExtension`

<img src="https://user-images.githubusercontent.com/74211155/152519639-b450c91d-039f-4899-9577-9968c732807e.png" width=604>
<img src="https://user-images.githubusercontent.com/74211155/152519972-c3569856-057c-44df-af5f-1c351872ce09.png" width=335>

2. Adding the `ExtensionInfo` annotation, place the following right above the `public class` declaration in the file you just created and change the values to match your extension
```java
@ExtensionInfo(
        Title = "Example extension",
        Description = "This is just an example",
        Version = "0.1",
        Author = "WiredSpast"
)
```
3. Make the class extend the `Extension` class by adding `extends Extension` right behind the `public class ExampleExtension` declaration
4. Add a constructor to your class which matches the `super` class, add in the following between the `{ }`
```java
public ExampleExtension(String[] args) {
    super(args);
}
```
5. Add a main method to your file, this will allow you to run your extension
```java
public static void main(String[] args) {
    new ExampleExtension(args).run();
}
```
6. In case your IDE hasn't done it for you yet add the following imports at the top of the file:
```java
import gearth.extensions.Extension;
import gearth.extensions.ExtensionInfo;
```
> Note: Make sure to change `ExampleExtension` in step 4 and 5 to the name of your class file

Your class file should now look like this:
```java
import gearth.extensions.Extension;
import gearth.extensions.ExtensionInfo;

@ExtensionInfo(
        Title = "Example extension",
        Description = "This is just an example",
        Version = "0.1",
        Author = "WiredSpast"
)
public class ExampleExtension extends Extension {
    public ExampleExtension(String[] args) {
        super(args);
    }

    public static void main(String[] args) {
        new ExampleExtension(args).run();
    }
}
```
Your base is now all set up, to learn how to intercept and/or send packets jump to the 

***

## Creating a GUI extension
// TODO
# Intercepting and/or sending packets
// TODO