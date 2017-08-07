# Introduction

This page records some conventions to be followed as part of the project.

## Branching

There are multiple best practices out there that control branching: [GitFlow](https://datasift.github.io/gitflow/IntroducingGitFlow.html) and [GitHub-Flow](http://scottchacon.com/2011/08/31/github-flow.html) seem to be the more popular ones. This project, being a smaller one aimed at a small set of users, developed by part time developers without dedicated support (and need) of devops people will use GitHub-Flow.

As per GitHub-Flow (GHF), the `master` branch is only for deployment purposes. Feature branches from `master` will be utilized for developing an epic/story/spike. Please use descriptive names for each feature branch.

Merges of feature branches to `master` will only happen via pull requests.

## Code

Package names should always start with `com.boundlessgeo.ps.turbopsapi` followed by the component where a class belongs like `model`, `repositories`, 'controllers`, `templates` etc. CamelCase should be used for descriptive class, method and variable names.