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

# Phases

Phases are used to separate an application into distinct processing modes or "screens". For example, a game might have a menu screen, a play screen, and a high scores screen. Each of these process in distinctly different ways, and thus should be implemented as distinct Phases. Phases are named and composed (of a Model, View and Controller) but never overridden (final class).

The Phaser manages Phase changes. You may create Phases which you would then add to the Phaser using app.phaser.add(...) manually, or use the AppBuilder? (JS) to do this for you from some markup / configuration data. The Phaser is also never to be overridden (final class).

A Phase contains your custom Model, View and Controller specific to that Phase of your application. Only one Phase can be active at a time, and that Phase runs various Ctrl and View methods on every framework (global) update, affecting the Model and rendering an updated View of your application environment. Phase is named, and composed of it's respective MVC, but never overridden (final class).

# Ctrls (Controllers)
The Controller / Ctrl (specifically the update/simulate function) holds your logic that affects the model based on other model values. Generally, Ctrl does not and should not access raw input information... although it is capable of doing so. This is because Views are meant to translate raw input into meaningful Model information (see below) for the Ctrl to use during simulate(). Override Ctrl with your custom methods and data members in order to update the Application/Phase state (AKA "simulate world state") after input has been translated into the data model for use, but before rendering takes place.

# Views
View(s) have a twofold purpose: firstly to render to the display (obviously), and secondly to receive input: the currently focused View will translate raw input into meaningful, Application- or Phase-specific Model state... the focused View acts as the intermediary that translates raw device channel input into meaningful game state information within the data model (the true state of the simulation) so that it may be acted upon by the Ctrl and used for rendering, each framework update. This avoids simulation logic from being tightly coupled to raw inputs which may change based on controller bindings, connected devices and so on. While every Phase is associated with a single root View (which tends to represent the whole screen for that Phase), the root View may further contain subviews, and so on, creating a View tree (similar to the concept of a scenegraph). Any Views that are disabled will not receive input or produce output even though they remain in the View tree. Each View may react both to View state (which tends to be ephemeral) and Application/Phase Model state, in order to render itself. Override View with your custom methods and data members to handle input before the Ctrl simulates the world, and output / render the View after the Ctrl simulates the world.


# Disjunction's loop vs. DOM JS events ==

See an [FAQ#Why_forego_the_JS_event_model_in_favour_of_a_loop-based_model? introduction] to the fundamental conflict between an event- and a loop-based processing model. Disjunction is inherently synchronous; event handlers are the tail-end of asynchronous operations. Asynchronous ops may break ordering in a synchronous processing model. In order to maintain synchronicity, we must handle events correctly within disjunction.

Given their ubiquity, it is impossible to move away from JS events completely. With disjunction, we need things to happen in an orderly fashion and it is crucial to maintain readable, linear code-flow (which event handlers break); so where may we initiate asynchronous calls and delegate event handlers for these?

| *Initiate async call* | *in method* | *Note* |
|-----------------------|-------------|--------|
| YES  | Ctrl.start | |
| NO  | Ctrl.simulate | Obscures code flow, confounds ordering |
| NO | Ctrl.finish| Event will never be handled |
| YES  | View.start | |
| YES  | View.input | |
| NO  | View.output | Rendering should not be generating events |
| NO  | View.finish | Event will never be handled |
| YES  | Timeline.start| |
| NO  | Timeline.simulate | Obscures code flow, confounds ordering | 
| YES  | Timeline.input | |
| NO  | Timeline.output | Rendering should not be generating events |
| YES  | Timeline.finish | |
| YES  | Service methods | Store state for most asynch ops |

In short, simulate(), output() and finish() should not contain async calls or set up handlers for such.

So when when we do need to handle events, how should we do this?

* Handling DOM mouse events on DOM elements that product such, e.g. buttons, sliders, scrollbars, should be done by a custom function on the containing View (accessible via event.target.view).
* Other event handlers tend to be results of XHRs, webservice calls, !WebSockets communications, disk access, etc. In such cases it is a good idea to encapsulate the handlers in a Service devoted to that particular purpose. These handlers should store event results as part of the service state, which Views and Ctrls may access when needed.

Lastly, where event handlers are needed, it is a good idea not to nest them, instead making them separate methods on your service and chaining them (using ES5's bind functionality as seen in examples). This, however, is more of a suggestion that a mandate.


# 


# 


# 