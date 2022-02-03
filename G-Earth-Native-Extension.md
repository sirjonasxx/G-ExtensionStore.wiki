* [Development environment](#development-environment)
  * [Environment setup](#environment-setup)
    * [Creating a new Maven project](#creating-a-new-maven-project)
    * [Setting up your Maven Environment](#seting-up-your-maven-environment)
      * [Adding G-Earth to your local Maven repository](#adding-g-earth-to-your-local-maven-repository)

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
mvn install:install-file -Dfile=G-Earth.jar -DgroupId=G-Earth -DartifactId=G-Earth -Dversion=1.5.0 -Dpackaging=jar
```

<img src="https://user-images.githubusercontent.com/74211155/152446822-176b85b6-6c3c-4bcf-a7c2-1d16d138a6df.png" width=676>

> Note 1: The `mvn` part of the command is already present in the window, make sure not to put it in double<br>
> Note 2: Make sure to change the `-DVersion` value if you happen to be installing another version of the G-Earth.jar

4. Now you can delete the `G-Earth.jar` file from your project

#### Setting up the `pom` file
// TODO continue
