# Introduction

`turbopsapi` is essentially a [Spring Boot](https://projects.spring.io/spring-boot/) application. Familiarity with Spring Boot is helpful to get started but not a necessity. One can pick up the various aspects of the various technologies used in this project by following this guide. In the following, it will be assumed that STS is being used as the IDE. However, STS is NOT a requirement and can be managed by any IDE.

# Prerequisites

Please ensure that Java 1.8 is installed (both SDK and runtime) on your machine.

[Spring Tool Suite (STS)](https://spring.io/tools) is an Eclipse variant developed by Pivotal that has been enhanced to work with Spring projects. Almost everything will be pretty much automatic once Java 1.8 and STS are installed. Typically Gradle should be bundled with STS. In case it is not, you can open up STS and go to Help -> Install New Software, add [this](http://download.eclipse.org/buildship/updates/e45/releases/1.0) software site by clicking on the Add button next to the text box associated with "Work with:" and then select the "Buildship: Eclipse Plug-ins for Gradle" module and click on the Finish button.

# Setting up Lombok

[Project Lombok](https://projectlombok.org/) aims to reduce the generation of all boilerplate code in Java classes by introducing annotations. These annotations are processed at compile time and on an ongoing basis within an IDE. However, STS needs to be configured appropriately to ensure the correct invocation of the Lombok runtime that handles the annotation processing.

Download the Lombok JAR file from [this location](https://projectlombok.org/download). Once downloaded, double-click the `lombok.jar` file and follow the steps described [here](https://projectlombok.org/setup/eclipse). However, if the validation via the About Eclipse dialog fails, follow these steps to include Lombok:
* Shut down STS if it is running.
* Copy the `lombok.jar` file to the location where Eclipse is installed: On a Mac, right click on the STS icon, go to Options -> Show in Finder. In the Finder window, the STS.app will be highlighted (the .app part will not show up).Right click on the highlighted app and click on Show Package Contents. This takes the Finder window to the Contents folder of the app. Click on Contents, then on MacOS. Copy the downloaded `lombok.jar` to MacOS, right next to the STS executable.
* Change the `STS.ini` file: Go back to the Contents folder and from there go to Eclipse. The `STS.ini` file exists in the Eclipse folder. In that file add `-javaagent:lombok.jar` as the last line of that file. Save `STS.ini`.
* Restart STS and verify if the Lombok version is listed after copyright text in the About Eclipse dialog.

There is one more step to ensure the smooth functioning of Lombok that will be described in the next section.

# Setting up a project

When you clone a branch of the [TurboPS API Git repo](https://github.com/boundlessgeo/turbopsapi), it should be in a state that can be directly be directly imported into [Spring Tool Suite (STS)](https://spring.io/tools). As mentioned before, you can use any IDE of your choice but this wiki will assume the use of STS.

The process explained below will assume a checkout of the [`api-security`](https://github.com/boundlessgeo/turbopsapi/tree/api-security) branch. The same process should be applicable to any branch. 

> ***Note:*** Development on the `master` branch is highly discouraged. All dev work should be performed on feature branches with appropriate PRs and merges to the `master` branch. A CI process to integrate, test and deploy to UAT should be defined on the `master` branch.

Using a client like [SourceTree](https://www.sourcetreeapp.com/) or from the command line clone the `api-security` branch. As mentioned previously, the project is managed by [Gradle](https://gradle.org/). Hence, after the cloning process, setting up the project and its dependencies is all managed by the Gradle plugin within STS. To start the process, in STS, click on File -> Import and then select Gradle -> Gradle Project. Click on the Next button. In the next window of the wizard, select the location where the `api-security` branch was cloned for the Project root directory. Click on the Finish button. (There is no need to go through the rest of the windows of the wizard.) If all goes well, then the project will be imported and built based on the information contained in the Gradle file, `build.gradle` and the particular Gradle setup that is available. If Gradle has to download all the dependencies the whole process will take a while but it is only one time.

After the initial Gradle build is completed, the Lombok jar file needs to be added to the project build classpath to enable the compile time generation of the boilerplate code. In STS, the process is as follows:
* Click on the project name in the Package Explorer. Then right click to activate the project menu
* From the menu select Properties and then Java Build Path
* In the Java Build Path dialog, click on Add Library
* In the Add Library dialog, select User Library and then click on the Next button
* In the User Library step click on the User Libraries button which opens up yet another dialog
* In that dialog click on the New button and name your library `Lombok` and click ok; this creates a new User Library
* A jar file now needs to be added to that user library. Click the Add External JARs button which opens up the file dialog. Find the `lombok.jar` file and click Ok/Select/Open (depending on platform)
* Finally click on all acceptance buttons to finalize the inclusion of the Lombok jar to the project

After adding the jar file, click on the STS window menu -> Project -> Clean. The option Build Automatically should be preselected so that the moment Clean is clicked, the IDE build process kicks in. Finally, run the Gradle run configuration one more time.

# PostgreSQL

The TurboPS API will be using a PostgreSQL database. Please download the appropriate version of the database from [here](https://www.postgresql.org/download/). It might also be helpful to also download [pgAdmin](https://www.pgadmin.org/download/) to perform typical database management tasks using a graphical interface. However, pgAdmin is not a necessity.

For a local dev environment, no other setup is necessary for the database. Schema and table creation will be managed by the JPA manager as part of the application startup routine. The production environment setup will be completely different and will be discussed separately.

# Running the application

To run the application, a Run Configuration needs to be set up in STS. Follow the steps to set up one:
* From the STS menu, navigate to Run -> Run Configurations
* In the Run Configurations dialog, under Spring Boot App press the New button (as the instructions say when you click on Spring Boot App), a new configuration opens up
* Change the name from `New_configuration` to `turbopsapi-api-security`, choose `turbopsapi-api-security` in the Project dropdown, Main type = `com.boundlessgeo.ps.turbopsapi.TurbopsapiApplication`. These changes are to be made in the Spring Boot of the new configuration. Leave everything else to the default values.
* Click Apply
* Click Run

Start the PostgreSQL database.

If everything has been configured properly, then the Gradle run tasks are invoked and the typical Spring Boot startup screen shows up.