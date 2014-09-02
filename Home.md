Please refer to the old repository's wiki at https://code.google.com/p/disjunction

![disjunction class diagram](http://www.gliffy.com/go/publish/image/6102142/M.png)

Use the [interactive version of the above diagram](http://www.gliffy.com/go/publish/6102142) explaining disjunction's structure.

# App

The App is the core of all disjunction's processing.

There are two ways to create the App at present:

* Set up the App structure as markup (HTML, XML) for use by the AppBuilder - RECOMMENDED
* Manually create App with its associated Timer, Phases, Services, Inputs and Model/View/Controller per Phase.

# Phases

Phases are used to separate an application into distinct processing modes or "screens". For example, a game might have a menu screen, a play screen, and a high scores screen. Each of these process in distinctly different ways, and thus should be implemented as distinct Phases. Phases are named and composed (of a Model, View and Controller) but never overridden (final class).

The Phaser manages Phase changes. You may create Phases which you would then add to the Phaser using app.phaser.add(...) manually, or use the AppBuilder? (JS) to do this for you from some markup / configuration data. The Phaser is also never to be overridden (final class).

A Phase contains your custom Model, View and Controller specific to that Phase of your application. Only one Phase can be active at a time, and that Phase runs various Ctrl and View methods on every framework (global) update, affecting the Model and rendering an updated View of your application environment. Phase is named, and composed of it's respective MVC, but never overridden (final class).
Our instance of App contains:

* Phaser and its Phases.
* InputHub and its input devices.
* ServiceHub with any available services.
* Timer which is the basis of disjunction's loop. Application is never overridden (final class).
* Application-level Model (for optional use), which may be used both for data that is general to all Phases, or that we wish to pass between Phases when changing phase.