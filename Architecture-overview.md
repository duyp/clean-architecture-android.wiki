I have worked in several companies, involved in many projects and have seen that many developers didn't care much about software architecture but more about frameworks, DBs, tools... 

Well, that is the problem! You couldn't make high quality software (functional suitability, testability, maintainability, performance efficiency...) without applying a good architecture regardless which framework, database, tools you're using. Maybe you are making more and more technical debts even your knowledge about Android platform / SDK is pretty good.

## The clean architecture
Over the last several years we’ve seen a whole range of ideas regarding software architecture, but I found that the clean architecture is a better one, it integrates all of these architectures into a single actionable idea. I don't talk about its principle which you can find [here][1], but how to apply it into an Android application.

![the clean architecture](http://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

Anyway, some important things should be noted:
- Clean architecture produces **domain-centric** systems in which the domain (entities and business rules) is the core and the most important part. Please read [this article][2] to understand why domain should be the heart of system.
- **Dependency rules** only point inward, inner circles don't know anything about outer circles, any changes in outer circles will not make impact to inner circles. Since the domain is the most inner circles, thus it's independent of UI, DB, framework or any external agency which are in the outer circles.
- **Data flow is not dependency rules**. The data may go from DB through controller, enter domain and applied with some business logics, then through presenter and finally displayed on the UI. To archive this data flow without breaking dependency rules, depends on the language, for example in Java we can use interface or RxJava's Observable stream.
- **Data transformation between layers**: data passing across boundaries should be isolated and simple structure. For example to get data from DB or API, you have to annotate the model object with some tool specifications to make the query work, then you shouldn't modify your domain model to work with specific DB or API, this violates dependency rules since domain shouldn't care about DB or API. Therefore you should have a clean object for DB, one for API, then map them to domain model before passing it.

## Layers and Modularization
This diagram represents how we modularize an Android project with clean architecture:

![modularization](https://github.com/duyp/clean-architecture-android/blob/master/documentation/images/clean-architecture-modules.png)


[1]: http://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
[2]: https://crosp.net/blog/software-architecture/clean-architecture-part-1-databse-vs-domain/