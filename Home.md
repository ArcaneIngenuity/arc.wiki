Please refer to the old repository's wiki at https://code.google.com/p/disjunction

![disjunction class diagram](http://www.gliffy.com/go/publish/image/6102142/M.png)

Use the [interactive version of the above diagram](http://www.gliffy.com/go/publish/6102142) explaining disjunction's structure.

# App

The App is the core of all disjunction's processing.

There are two ways to create the App at present:

* Set up the App structure as markup (HTML, XML) for use by the AppBuilder - RECOMMENDED
* Manually create App with its associated Timer, Phases, Services, Inputs and Model/View/Controller per Phase.

Our instance of App contains:

* Phaser and its Phases.
* InputHub and its input devices.
* ServiceHub with any available services.
* Timer which is the basis of disjunction's loop. Application is never overridden (final class).
* Application-level Model (for optional use), which may be used both for data that is general to all Phases, or that we wish to pass between Phases when changing phase.