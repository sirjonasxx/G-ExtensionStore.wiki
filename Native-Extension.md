* [Development environment](#development-environment)
  * [Environment setup](#environment-setup)
    * [Creating a new Maven project](#creating-a-new-maven-project)
    * [Setting up your Maven Environment](#seting-up-your-maven-environment)
      * [Adding G-Earth to your local Maven repository](#adding-g-earth-to-your-local-maven-repository)
      * [Setting up the `pom` file](#setting-up-the-pom-file)
* [Creating your extension base](#creating-your-extension-base)
  * [Creating a console extension](#creating-a-console-extension)
  * [Creating a GUI extension](#creating-a-gui-extension)
    * [Creating your controller class](#creating-your-controller-class)
    * [Creating your `FXML` file](#creating-your-fxml-file)
    * [Creating your launcher class](#creating-your-launcher-class)
* [Running the extension from your IDE](#running-the-extension-from-your-ide)
* [Intercepting and/or sending packets](#intercepting-andor-sending-packets)
* [Included parsers](#included-parsers)

# Development environment
Any IDE with Java support can be used to create a G-Earth extension using the G-Earth Native Extension framework, for this guide we'll be using IntelliJ.

## Environment setup
### Creating a new Maven project
G-Earth is written as a Maven project, this allows G-Earth and it's extension framework to be used as dependencies in other projects. For this reason it's best to also create your extension as a Maven project.

1. Create a new Maven project with Java 1.8 as the Project JDK (Java 1.8 is recommended since G-Earth itself was also build using Java 1.8)

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152442638-9268cd74-ae8e-43ae-9ee4-85ff4b1d85d7.png" width=808>
</p>

2. Give your project a name, editing the `GroupId`, `ArtifactId` and `Version` is optional

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152443134-5cebb887-9578-4dce-85f4-ed77f8a8f294.png" width=780>
</p>

IntelliJ will generate the following project files for you

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152443511-60765eb4-343e-485a-8de0-3bb98bc26b31.png" width=155>
</p>

***

### Setting up your Maven Environment
#### Adding G-Earth to your local Maven repository
> Note: You only have to do this one time, unless you want to add a new version of G-Earth to the repository.<br>
> If you've already have G-Earth in your local Maven repository you can [skip to the next step](#setting-up-the-pom-file).

1. Copy `G-Earth.jar` into your project at root level, you will find the jar file in the folder where you have G-Earth installed

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152444565-fe09c191-f774-481f-9678-9bce0d6a541e.png" width=156>
</p>

2. Open the Maven side panel in IntelliJ which you will find in the right sidebar and click the <img src="https://user-images.githubusercontent.com/74211155/152445193-1d684b97-6e88-4eb7-b1ee-d52a58681220.png" width=26> icon

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152444966-60da0179-af4f-458a-a2ec-71aef4790e8e.png" width=384>
</p>

3. Copy the following Maven command and paste it into the window that opened after clicking the <img src="https://user-images.githubusercontent.com/74211155/152445193-1d684b97-6e88-4eb7-b1ee-d52a58681220.png" width=26> icon and press enter to run it
```css
mvn install:install-file -Dfile=G-Earth.jar -DgroupId=G-Earth -DartifactId=G-Earth -Dversion=1.5.2 -Dpackaging=jar
```

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152516639-75c50089-b458-4cff-a551-72b8d0392a0e.png" width=678>
</p>

> Note 1: The `mvn` part of the command is already present in the window, make sure not to put it in twice<br>
> Note 2: Make sure to change the `-DVersion` value if you happen to be installing a different version of the G-Earth.jar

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

1. Add G-Earth as a dependency by adding the following under the `<properties>...</properties>` part of your `pom` file
```xml
<dependencies>
    <dependency>
        <groupId>G-Earth</groupId>
        <artifactId>G-Earth</artifactId>
        <version>1.5.2</version>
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
            <version>1.5.2</version>
        </dependency>
    </dependencies>
</project>
```

***

# Creating your extension base
The Native Extension framework allows you to create two types of extension, console extensions and GUI extensions.

> Note: The next section will focus on the setup of a console extension, if you want to setup a GUI extension you can [jump over this section](#creating-a-gui-extension).

## Creating a console extension
1. Create a new `Java Class` file in the `main/java` folder and name it after your extension, in my case `ExampleExtension`

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152519639-b450c91d-039f-4899-9577-9968c732807e.png" width=604>
  <img src="https://user-images.githubusercontent.com/74211155/152519972-c3569856-057c-44df-af5f-1c351872ce09.png" width=335>
</p>

2. Add the `ExtensionInfo` annotation by placing the following right above the `public class` declaration in the file you just created and change the values to match your extension
```java
@ExtensionInfo(
        Title = "Example extension",
        Description = "This is just an example",
        Version = "0.1",
        Author = "WiredSpast"
)
```

3. Make the class extend the `Extension` class by adding `extends Extension` right behind the `public class ExampleExtension` declaration
```java
public class ExampleExtension extends Extension {
```

4. Add a constructor to your class which matches the `super` class
```java
public ExampleExtension(String[] args) {
    super(args);
}
```

5. Add the following main method to your file, this will allow you to run your extension
```java
public static void main(String[] args) {
    new ExampleExtension(args).run();
}
```

6. In case your IDE hasn't done it for you yet, add the following imports at the top of the file:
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
Your base is now all set up, to test if your base works you can jump to the ["Running your extension from your IDE"](#running-the-extension-from-your-ide) section.

***

## Creating a GUI extension
A GUI extension requires a base of 3 files
* [Controller class](#creating-your-controller-class)
* [FXML file](#creating-your-fxml-file)
* [Launcher class](#creating-your-launcher-class)

### Creating your controller class
1. Create a new `Java Class` file in the `main/java` folder and name it after your extension, in my case `ExampleExtension`

<p align="center">
<img src="https://user-images.githubusercontent.com/74211155/152519639-b450c91d-039f-4899-9577-9968c732807e.png" width=604>
<img src="https://user-images.githubusercontent.com/74211155/152519972-c3569856-057c-44df-af5f-1c351872ce09.png" width=335>
</p>

2. Add the `ExtensionInfo` annotation by placing the following right above the `public class` declaration in the file you just created and change the values to match your extension
```java
@ExtensionInfo(
        Title = "Example extension",
        Description = "This is just an example",
        Version = "0.1",
        Author = "WiredSpast"
)
```

3. Make the class extend the `ExtensionForm` class by adding `extends ExtensionForm` right behind the `public class ExampleExtension` declaration
```java
public class ExampleExtension extends ExtensionForm {
```

4. In case your IDE hasn't done it for you yet, add the following imports at the top of the file:
```java
import gearth.extensions.ExtensionForm;
import gearth.extensions.ExtensionInfo;
```

Your controller class should now look like this:
```java
import gearth.extensions.ExtensionForm;
import gearth.extensions.ExtensionInfo;

@ExtensionInfo(
        Title = "Example extension",
        Description = "This is just an example",
        Version = "0.1",
        Author = "WiredSpast"
)
public class ExampleExtension extends ExtensionForm {
}
```

***

### Creating your FXML file
1. Create a new `FXML file` in the `main/resources` folder and name it same way as your controller class, in my case `ExampleExtension.fxml`

<p align="center">
<img src="https://user-images.githubusercontent.com/74211155/152535252-d104c55e-9ed1-41a3-a447-01de1eedcf71.png" width=725>
</p>

2. The created file will already contain a base, in this base you will find the value `fx:controller` replace this value by the name of your controller class (Leave out the `.java`)

Afterwards your file should look like this:

```fxml
<?xml version="1.0" encoding="UTF-8"?>

<?import java.lang.*?>
<?import java.util.*?>
<?import javafx.scene.*?>
<?import javafx.scene.control.*?>
<?import javafx.scene.layout.*?>

<AnchorPane xmlns="http://javafx.com/javafx"
            xmlns:fx="http://javafx.com/fxml"
            fx:controller="ExampleExtension"
            prefHeight="400.0" prefWidth="600.0">

</AnchorPane>
```
3. To create your GUI layout it's easiest to switch to IntelliJ's build in Scene Builder which you can find at the bottom of your screen when you have the `FXML` file open

<p align="center">
<img src="https://user-images.githubusercontent.com/74211155/152538394-c6ac0ce1-9f18-4a07-bd81-00564ab17644.png" width=467>
</p>

> Note 1: If you haven't used the Scene Builder before you will be asked to download the Scene Builder Kit and JavaFX<br>
> Note 2: If you are using a different IDE you can download and install the scene builder from [here](https://www.oracle.com/java/technologies/javafxscenebuilder-1x-archive-downloads.html)

4. Using the Scene Builder you can easily drag components from the left column onto your form canvas and edit it's properties in the right column

#### Connecting the added components to your controller class

##### Adding a clicklistener to a button

1. Add a public clicklistener method to your controller class which has exactly one parameter `ActionEvent event` and returns `void`

```java
public class ExampleExtension extends ExtensionForm {
    ...

    public void onButtonClick(ActionEvent event) {
        // Code to run on button click
    }

    ...
}
```

2. Select the button in the Scene builder and set the `On Action` value in the `Code` section of the button's properties to the name of your created clicklistener method.

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152541635-aa59f22b-c72d-47b1-bbcf-45e92d95a4ff.png" width=235>
</p>

##### Making a component accessible in the controller class

1. Give the component a unique `fx:id` in the `Code` section of the component's properties

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152542307-c89fb1e1-1abd-4dc3-b2c9-bea2d4836c22.png" width=235>
</p>

2. Add a public variable with the same name and correct JavaFX class type to your controller class

```java
public class ExampleExtension extends ExtensionForm {
    ...
    public Label myLabel;

    ...
}
```

> Note: Info on how to interact with every different component type can be found [here](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/control/package-frame.html).

***

### Creating your Launcher class

1. Create a new Java class in the `main/java` folder and give it a name preferably ending in Launcher

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152543910-76d94878-a729-4587-aca9-edabf87e22d8.png" width=702.5>
  <img src="https://user-images.githubusercontent.com/74211155/152544829-7124dd6e-4109-4077-bdb3-517fd81c5a12.png" width=333.5>
</p>

2. Make the class extend the `ExtensionFormCreator` class by adding `extends ExtensionFormCreator` behind the `public class ExampleExtensionLauncher` declaration

```java
public class ExampleExtensionLauncher extends ExtensionFormCreator {
```

3. Add the following method to your Launcher class, this method will load in the `FXML` file and create the window which will be display your GUI

```java
@Override
public ExtensionForm createForm(Stage primaryStage) throws Exception {
    FXMLLoader loader = new FXMLLoader(getClass().getResource("ExampleExtension.fxml")); // Change fxml filename to correct name
    Parent root = loader.load();

    primaryStage.setTitle("Example Extension"); // Change window title to the name of your extension
    primaryStage.setScene(new Scene(root));
    primaryStage.getScene().getStylesheets().add(GEarthController.class.getResource("/gearth/themes/G-Earth/styling.css").toExternalForm());
    primaryStage.getIcons().add(new Image(GEarth.class.getResourceAsStream("/gearth/themes/G-Earth/logoSmall.png"))); // Change this line if you want a custom icon

    primaryStage.setResizable(false);
    primaryStage.sizeToScene();

    return loader.getController();
}
```

> Note 1: Make sure to change the name of the FXML file and the window title to match your extension <br>
> Note 2: If you want a custom icon for your extension place a PNG version of your icon in the `main/resources` folder and replace `GEarth.class.getResourceAsStream("/gearth/themes/G-Earth/logoSmall.png")` by `this.getClass().getResourceAsStream("<filename>")` with the name of your PNG instead of `<filename>`

4. Add the following main method to your Launcher class, this main method will be used to run your extension

```java
public static void main(String[] args) {
    runExtensionForm(args, ExampleExtensionLauncher.class);
}
```

> Note: make sure the class given as the second parameter of the `runExtensionForm` method matches your launcher class

5. In case your IDE hasn't done it for you yet make sure these imports are present at the top of your Launcher class file

```java
import gearth.GEarth;
import gearth.extensions.ExtensionForm;
import gearth.extensions.ExtensionFormCreator;
import gearth.ui.GEarthController;
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.scene.image.Image;
import javafx.stage.Stage;
```

Now your Launcher class file should look like this:
```java
import gearth.GEarth;
import gearth.extensions.ExtensionForm;
import gearth.extensions.ExtensionFormCreator;
import gearth.ui.GEarthController;
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.scene.image.Image;
import javafx.stage.Stage;

public class ExampleExtensionLauncher extends ExtensionFormCreator {
    @Override
    public ExtensionForm createForm(Stage primaryStage) throws Exception {

        FXMLLoader loader = new FXMLLoader(getClass().getResource("ExampleExtension.fxml"));
        Parent root = loader.load();

        primaryStage.setTitle("Example Extension");
        primaryStage.setScene(new Scene(root));
        primaryStage.getScene().getStylesheets().add(GEarthController.class.getResource("/gearth/themes/G-Earth/styling.css").toExternalForm());
        primaryStage.getIcons().add(new Image(GEarth.class.getResourceAsStream("/gearth/themes/G-Earth/logoSmall.png")));

        primaryStage.setResizable(false);
        primaryStage.sizeToScene();

        return loader.getController();
    }

    public static void main(String[] args) {
        runExtensionForm(args, ExampleExtensionLauncher.class);
    }
}
```

Now you have your base all set up.

# Running the extension from your IDE
Your extension class (or launcher class for a GUI extension) has a main method, this method will be used to run your extension.

1. Create a run configuration for your main class by right clicking the file containing your main method and click `Modify Run Configuration...` under `More Run/Debug`

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152548560-1577d886-c599-45d1-a94f-2a677d76ab00.png" width=727>
</p>

2. Put `-p 9092` in the `Program arguments` field, then click `Apply` and `OK`

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152549946-36d7f2ad-2810-47d5-9917-2f1c0318711c.png" width=631.5>
</p>

> Note: 9092 is the basic port G-Earth runs its extension socket on, if this port is already occupied G-Earth uses another port, you can find the correct port in the bottom left corner of the Extensions tab in G-Earth.

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152550411-719ce302-1d3c-4f8c-95b7-b69006d25f57.png" width=153>
</p>

3. Now you can find a play button in the top right corner of your IDE, clicking this play button will run your extension.

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152550740-2a702270-175f-4c3c-a012-d94f725f6edb.png" width=423>
</p>

4. The first time running your extension G-Earth will ask you to confirm the connection, check the `Remember my choice` checkbox and click `Yes`

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152551032-37da5c5d-7340-4543-a1cd-433fa4a2e3a2.png" width=422>
</p>

5. The extension should now be connected to G-Earth and be shown in the Extensions tab

<p align="center">
  <img src="https://user-images.githubusercontent.com/74211155/152551362-b6181293-acd8-4407-9351-bad112709879.png" width=620>
</p>

> Note: GUI extensions will have a play button displayed at the right side, clicking this will open the GUI you created.

# Intercepting and/or sending packets
Currently your extension doesn't do anything, to make it do something we have to intercept and/or send packets

## Intercepting packets
To intercept a packet we permanently add a listener, adding these listeners should only happen once when the extension first gets launched. To do this the Extension class has an `initExtension` method which we will override in our own extension.

Packets can be intercepted in 2 directions:
- To the hotel server: `HMessage.Direction.TOSERVER`
- To your client: `HMessage.Direction.TOCLIENT`

1. Override the `initExtension` method in your Extension class (or your Controller class for GUI extensions)
```java
@Override
protected void initExtension() {
    ...
}
```

2. Create a method which has exactly one parameter `HMessage hMessage`, this method will be called when the required packet passes by:

```java
private void onPacket(HMessage hMessage) {
    HPacket packet = hMessage.getPacket();
    ...
}
```

3. Link the created method to the packet header, name or hash or intercept every packet in the `initExtension` method.

- Intercept every packet going to the client

```java
@Override
protected void initExtension() {
    ...
    intercept(HMessage.Direction.TOCLIENT, this::onPacket());
    ...
}
```

- Intercept a packet with a specific header ID, in the example we're intercepting the packet with id 100 being send to the server

```java
@Override
protected void initExtension() {
    ...
    intercept(HMessage.Direction.TOSERVER, 100, this::onPacket());
    ...
}
```

> Note: If you are planning to add your extension to the Extension Store, you're required to not intercept packets by ID but by name or hash

- Intercept a packet with a specific header name, in the example we're intercepting the packet with the name `Chat` going to the client.

```java
@Override
protected void initExtension() {
    ...
    intercept(HMessage.Direction.TOSERVER, "Chat", this::onPacket());
    ...
}
```

## Sending packets
The same way that we can intercept packets going in both directions, we can also send packets in both directions:
- To the hotel server: `HMessage.Direction.TOSERVER`
- To your client: `HMessage.Direction.TOCLIENT`

### Creating packets
// TODO

### Manipulating packets
// TODO

### Sending the created packet

#### Sending packets to server
```java
sendToServer(packet);
```

#### Sending packet to client
```java
sendToClient(packet);
```

# Included parsers
// TODO

# Build in listeners
// TODO

# Packaging your extension
// TODO