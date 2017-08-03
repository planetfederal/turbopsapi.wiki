# Introduction

`turbopsapi` is essentially a [Spring Boot](https://projects.spring.io/spring-boot/) application. Familiarity with Spring Boot is helpful to get started but not a necessity. One can pick up the various aspects of the various technologies used in this project by following this guide.

# Setting up STS and other prerequisites

[Spring Tool Suite (STS)](https://spring.io/tools) is an Eclipse variant developed by Pivotal that has been enhanced to work with Spring projects. Please ensure that Java 1.8 is installed (both SDK and runtime) on your machine. Almost everything will be pretty much automatic once Java 1.8 and STS are installed. Typically Gradle should be bundled with STS. In case it is not, you can open up STS and go to Help -> Install New Software, add [this](http://download.eclipse.org/buildship/updates/e45/releases/1.0) software site by clicking on the Add button next to the text box associated with "Work with:" and then select the "Buildship: Eclipse Plug-ins for Gradle" module and click on the Finish button.

# Setting up Lombok

<To be completed>

# Setting up a project

When you clone a branch of the [Git repo](https://github.com/boundlessgeo/turbopsapi), it should be in a state that can be directly be directly imported into [Spring Tool Suite (STS)](https://spring.io/tools). As mentioned before, you can use any IDE of your choice but this wiki will assume the use of STS.

The process explained below will assume a checkout of the [`api-security`](https://github.com/boundlessgeo/turbopsapi/tree/api-security) branch. The same process should be applicable to any branch. 

> ***Note:*** Development on the `master` branch is highly discouraged. All dev work should be performed on feature branches with appropriate PRs and merges to the `master` branch. A CI process to integrate, test and deploy to UAT should be defined on the `master` branch.

Using a client like [SourceTree](https://www.sourcetreeapp.com/) or from the command line clone the `api-security` branch. As mentioned previously, the project is managed by [Gradle](https://gradle.org/). Hence, after the cloning process, setting up the project and its dependencies is all managed by the Gradle plugin within STS. To start the process, in STS, click on File -> Import and then select Gradle -> Gradle Project. Click on the Next button. In the next window of the wizard, select the location where the `api-security` branch was cloned for the Project root directory. Click on the Finish button. (There is no need to go through the rest of the windows of the wizard.) If all goes well, then the project will be imported and built based on the information contained in the Gradle file, `build.gradle` and the particular Gradle setup that is available. If Gradle has to download all the dependencies the whole process will take a while but it is only one time.

# Running the application

<To be completed>