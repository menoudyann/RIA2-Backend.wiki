# RIA2-Backend

## General 

This project involves the refactoring of my microservices implemented during the BI module. However, this time, it's being done using Spring framework, organized as microservices.

### Bibliographie

* [Microservice architercture example](https://www.youtube.com/watch?v=KJ0cSvYj41c)
* [Github Action with Cypress](https://www.youtube.com/watch?v=IEkRyElQ6VE)
* [Fix building script in Github Action configuration](https://stackoverflow.com/questions/69603768/how-to-fix-missing-build-script-using-cypress-github-actions)

## Label Detector 
### Naming Convention
This project follows the naming conventions specific to Java. [Here is a link to these conventions on the Oracle site](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html).

#### Tests
This project follows the naming conventions specific to jUnit. [Here is a link to these conventions](https://junit.org/junit5/docs/current/user-guide/#writing-tests)

### Branches Strategy

By default, there are two branches: **main and develop**. Main is the branch currently in production, develop is based on the same branch. 

To add a new feature, please create a branch from develop using Gitflow. [[To the Gitflow guide](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

### Choice of technologies

#### Java

I chose to code this project because Google offers an SDK for all their tools as well as documentation in Java with examples of code in this language and also because of my personal preferences.  Despite the years, Java is still a widely used language, as confirmed by [Github Octoverse](https://octoverse.github.com/2022/top-programming-languages).

#### Google Cloud Vision API V1 - Label Detection

I started my project with the Face Detection API, which provided information that was much less relevant to our project. So I modified my code slightly to use the Label Detector API, which this time produced data that was very relevant to process. 

#### Google Gson 

Google's Gson library is used to convert Java objects into their JSON representation and vice versa, making it easier to work with JSON data in Java applications. There was no need for me to spend time re-implementing such tools myself, and knowing that I'm already working with Google's tools in the project, this library fits perfectly into my ecosystem. 

### Commit Rules

I use very simple commit rules. The commit message **starts with an infinitive verb and describes the added/deleted content clearly in one sentence**. If your commit requires two sentences because the code added modifies two things, please make two separate commits. This is to improve readability and also simplify versioning.

### Bibliography

[Google Cloud Storage](https://cloud.google.com/java/docs/reference/google-cloud-storage/latest/overview)

[Google Cloud Vision API v1](https://cloud.google.com/vision/docs/labels)

[jUnit](https://junit.org/junit5/docs/current/user-guide/#writing-tests)

## Data Object 
### Naming Convention

#### Implementation

This project follows the naming conventions specific to Java. [Here is a link to these conventions on the Oracle site](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html).

#### Tests

This project follows the naming conventions specific to jUnit. [Here is a link to these conventions](https://junit.org/junit5/docs/current/user-guide/#writing-tests)

### Branches Strategy

By default, there are two branches: **main and develop**. Main is the branch currently in production, develop is based on the same branch. 

To add a new feature, please create a branch from develop using Gitflow. [[To the Gitflow guide](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

### Choice of technologies

#### Java

I chose to code this project because Google offers an SDK for all their tools as well as documentation in Java with examples of code in this language and also because of my personal preferences. Despite the years, Java is still a widely used language, as confirmed by [Github Octoverse](https://octoverse.github.com/2022/top-programming-languages).

#### Google Cloud Storage V1

I'd never had the opportunity to work with Google's tools. After analysis, their documentation as well as the community around their product is great and good. So I decided to discover their tools.

#### Google Gson 

Google's Gson library is used to convert Java objects into their JSON representation and vice versa, making it easier to work with JSON data in Java applications. There was no need for me to spend time re-implementing such tools myself, and knowing that I'm already working with Google's tools in the project, this library fits perfectly into my ecosystem. 

### Commit Rules

I use very simple commit rules. The commit message **starts with an infinitive verb and describes the added/deleted content clearly in one sentence**. If your commit requires two sentences because the code added modifies two things, please make two separate commits. This is to improve readability and also simplify versioning.

### Bibliography

[Google Cloud Storage](https://cloud.google.com/java/docs/reference/google-cloud-storage/latest/overview)

[Google Cloud Vision API v1](https://cloud.google.com/vision/docs/labels)

[jUnit](https://junit.org/junit5/docs/current/user-guide/#writing-tests)

