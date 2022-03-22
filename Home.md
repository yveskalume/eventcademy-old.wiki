An application that references events related to tech communities: Espacesis,GDG, WTM,GDSC,MLSA && academics meetups.

## Modules 
-   **`app` —** contains all the code related to the Presentation layer and all the things from Android SDK (the activity, fragments and viewmodel, services, etc.)
-   **`domain` —**  contains all the application’s business logic : entities, use cases and abstract representation of repositories(interfaces). This shouldn’t depend on anything from the **_app_** or **_data_** module and should also be independent of any framework.
-   **`data` —** contains concrete implementations of repositories and other data sources like databases or network, split into corresponding packages.
-   **`buildSrc` —** contains all the objects with Gradle Kotlin DSL that allow to manage dependencies, plugins and other information of the application in order to avoid redundancy in the `build.gradle.kts` files.
### Principle

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSBhjISUrL5-tNdnfmH3qvUXvYYhjaVU265cg&usqp=CAU)

The general principle is to use a basic **3 tiers architecture** respecting the unidirectional **_Dependency Rule_.** This rule specifies that each circle can depend only on the nearest inward circle.
The `domain`module shouldn't now about any other module, `data`depends only on `domain` module and `app` depends on both `domain` and `data`, it uses **usecase** classes from viewmodels or presenters to perform actions.

## Database collections

### users
- **entity** : `User` <br>
contains all users, each document uid is related to the user's uid in firebase auth.

### events
- **entity** : `Event` <br>
contains all events.
- **subcollections** : <br>
`attendees` : contains all users who's attending to an event <br>
`comments` : contains all event comments.

## Usecases
each usecase is represented by a class in the `domain` module.