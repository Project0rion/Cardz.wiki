Welcome to the Cardz wiki!

Separation of concerns achieved with:

* Activities (views)
* Presenter (presentation logic and business logic)
* DAOs (data access)
* Entities (data)

Libraries and Frameworks used:

* Dagger 2 for dependency injection
* Gson for json serialization

Design Patterns used:

* Observer (ActivityPresenter <-> PresentedActivity)
* Factory Method (PresentedActivity.createPresenter())
* Template Method (ActivityPresenter.inject())
* Abstract Factory (DAOFactory -> SharedPrefsDAOFactory)