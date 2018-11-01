I have worked in several companies, involved in many projects and have seen that many developers didn't care much about software architecture but more about frameworks, DBs, tools... 

Well, that is the problem! You couldn't make high quality software (functional suitability, testability, maintainability, performance efficiency...) without applying a good architecture regardless which framework, database, tools you're using. Maybe you are making more and more technical debt even your knowledge about Android platform / SDK is pretty good.

## The clean architecture
Over the last several years we’ve seen a whole range of ideas regarding software architecture, but I found that the clean architecture is a better one, it integrates all of these architectures into a single actionable idea. I don't talk about its principle which you can find [here][1], but how to apply it into an Android application.

![the clean architecture](http://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

## Layers and Modularization
This diagram represents how we modularize an Android project with clean architecture:

![modularization](https://github.com/duyp/clean-architecture-android/blob/master/documentation/images/clean-architecture-modules.png)




[1]: http://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html