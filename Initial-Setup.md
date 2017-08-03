# Introduction

`turbopsapi` is essentially a [Spring Boot](https://projects.spring.io/spring-boot/) application. Familiarity with Spring Boot is helpful to get started but not a necessity. One can pick up the various aspects of the various technologies used in this project by following this guide.

# Setting up a project

When you clone a branch of the [Git repo](https://github.com/boundlessgeo/turbopsapi), it should be in a state that can be directly be directly imported into [Spring Tool Suite (STS)](https://spring.io/tools). As mentioned before, you can use any IDE of your choice but this wiki will assume the use of STS.

The process explained below will assume a checkout of the [`api-security`](https://github.com/boundlessgeo/turbopsapi/tree/api-security) branch. The same process should be applicable to any branch. 

> ***Note:*** Development on the `master` branch is highly discouraged. All dev work should be performed on feature branches with appropriate PRs and merges to the `master` branch. A CI process to integrate, test and deploy to UAT should be defined on the `master` branch.

Using [SourceTree](https://www.sourcetreeapp.com/), clone the `api-security` branch by clicking New Repository and then Clone from URL:

