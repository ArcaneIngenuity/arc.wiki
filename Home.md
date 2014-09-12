Disjunction is a lightweight framework for real-time games, apps and simulations development. It exists primarily for JS and C usage; other languages may later be supported.

JS allows for rapid prototyping, while C supplies high performance and native platform control. The framework is structured to allow easy manual porting between these languages.

Disjunction implements several other conveniences for the real-time applications developer:

* Keeps application model state & associated logic separate from renderer state * rendering logic (MVC) - minimise tightly-coupled, brittle code.
* Timing and synchronisation are handled flexibly, effectively and transparently.
* Divides different phases of application processing up in a modular way.
* Provides minimal useful structure while maintaining performance benefits and synchronisation and ordering.
* (JS) DOM JS's event-based programming model to the loop-based familiar to real-time applications developers; no more callback hell.

Begin by reading the quick [Terminology](Terminology) guide.

Use the [interactive class diagram](http://www.gliffy.com/go/publish/6102142) to learn about disjunction's architecture.

![disjunction class diagram](http://www.gliffy.com/go/publish/image/6102142/M.png)


## App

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

## Phases

Phases are used to separate an application into distinct processing modes or "screens". For example, a game might have a menu screen, a play screen, and a high scores screen. Each of these process in distinctly different ways, and thus should be implemented as distinct Phases. Phases are named and composed (of a Model, View and Controller) but never overridden (final class).

The Phaser manages Phase changes. You may create Phases which you would then add to the Phaser using app.phaser.add(...) manually, or use the AppBuilder? (JS) to do this for you from some markup / configuration data. The Phaser is also never to be overridden (final class).

A Phase contains your custom Model, View and Controller specific to that Phase of your application. Only one Phase can be active at a time, and that Phase runs various Ctrl and View methods on every framework (global) update, affecting the Model and rendering an updated View of your application environment. Phase is named, and composed of it's respective MVC, but never overridden (final class).

## Ctrls (Controllers)
The Controller / Ctrl (specifically the update/simulate function) holds your logic that affects the model based on other model values. Generally, Ctrl does not and should not access raw input information... although it is capable of doing so. This is because Views are meant to translate raw input into meaningful Model information (see below) for the Ctrl to use during simulate(). Override Ctrl with your custom methods and data members in order to update the Application/Phase state (AKA "simulate world state") after input has been translated into the data model for use, but before rendering takes place.

## Views
View(s) have a twofold purpose: firstly to render to the display (obviously), and secondly to receive input: the currently focused View will translate raw input into meaningful, Application- or Phase-specific Model state... the focused View acts as the intermediary that translates raw device channel input into meaningful game state information within the data model (the true state of the simulation) so that it may be acted upon by the Ctrl and used for rendering, each framework update. This avoids simulation logic from being tightly coupled to raw inputs which may change based on controller bindings, connected devices and so on. While every Phase is associated with a single root View (which tends to represent the whole screen for that Phase), the root View may further contain subviews, and so on, creating a View tree (similar to the concept of a scenegraph). Any Views that are disabled will not receive input or produce output even though they remain in the View tree. Each View may react both to View state (which tends to be ephemeral) and Application/Phase Model state, in order to render itself. Override View with your custom methods and data members to handle input before the Ctrl simulates the world, and output / render the View after the Ctrl simulates the world.


## (JS) Disjunction's loop vs. DOM events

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

...simulate(), output() and finish() should not contain async calls or set up handlers for such.

So when when we do need to handle events, how should we do this?

* Handling DOM mouse events on DOM elements that product such, e.g. buttons, sliders, scrollbars, should be done by a custom function on the containing View (accessible via event.target.view).
* Other event handlers tend to be results of XHRs, webservice calls, !WebSockets communications, disk access, etc. In such cases it is a good idea to encapsulate the handlers in a Service devoted to that particular purpose. These handlers should store event results as part of the service state, which Views and Ctrls may access when needed.

Lastly, where event handlers are needed, it is a good idea not to nest them, instead making them separate methods on your service and chaining them (using ES5's bind functionality as seen in examples). This, however, is more of a suggestion that a mandate.


## Timelines: Improved Events

Timelines are a newer, better event that crucially are _loop-synchronised_ and _have duration_. They group, in a single class / module, code that denotes the beginning, duration, and end of a task or process.

Because disjunction's MVC separates logic along Ctrl and View lines, code which should be viewed as a linear flow will be fragmented between View.input(), Ctrl.simulate(), and View.output(). We thus tend to have to jump around between Ctrl and View files to follow what is happening, making code maintenance difficult in some circumstances. Furthermore, filling the above functions with conditionals for a range of different (and potentially concurrent) processes or tasks can create clutter in these functions very quickly, in any Phase that carries moderately complex logic. 

Timeline, however, has two methods, istoStart() and isToFinish(), which are called in framework code and in so doing automatically trigger the Timeline's start() and finish() functions respectively under the correct conditions. The current set of tasks that have been start()ed are then run every frame till they finish(), which is again, detected by the framework. All of this is handled directly within Phase, which is framework-internal.

Thus Timeline allows you to see the lifetime of a task or process:

 # under what conditions it will start (usually based on journalled values changing)
 # under what conditions it will finish
 # logic comprising its start
 # logic comprising its ongoing updates
 # logic comprising its finish

Use of Timelines is recommended wherever finite-lifetime tasks are expected, whether these are controlling a physics body till it comes to rest, activating an AI when a player character enters a new area, or dragging an object in an editor application.

Timelines are disjunction's replacement for events, cleanly encapsulating not only the ability to produce a one-off action, but also to produce an ongoing action with start and finish based off changing conditions in the data Model, making it an extremely powerful pattern.

P.S. Timelines need not be registered at the Phase level; instead -- or additionally -- they may be registered and run by user-defined code in View and Ctrl, allowing for even finer control.


## Model Journalling

Model data members often need some association with their previous value (i.e. the value they had in the last framework update) in order for us to compare and see whether a change has just occurred. This is due to the loop-based approach taken by disjunction, different from event-based processing where a change immediately triggers a series of function calls.

In order to store the last value (as well as values from even earlier global updates), we use what is called model journalling. Model journalling consists of specifying certain special arrays of predefined length and type on the Model (Application or Phase) either in the Model's constructor or Ctrl.start(); these arrays are automatically updated by disjunction to shift all older values back *before* any new changes can be made to *current* value (which is always element zero [0] in the array). The array is the journal: It is a history of values that goes back N frames, where N is the size of the journal specified when it is created. Under most circumstances, we use N=2, since we only need to know the current and last values in order to detect a change; however in certain circumstances, it can also be useful to create longer journals where an ongoing history is required.

Model also supplies some standard methods to enable easy comparison between journal values in order to quickly determine both whether a change has occurred, and for numeric members, what the delta was.


## Order of Processing

The following occurs on every timer tick / framework update, for the current Phase:

1. get raw input state
2. determine pointer-focused View
3. update model journals
4. process raw input in context of focused View to create meaningful Model state
5. controller simulation using up-to-date Model state
6. render Views recursively from root View down using fresh Model state

See the [interactive flow diagram](http://www.gliffy.com/go/publish/image/6119034).

![disjunction flow diagram](http://www.gliffy.com/go/publish/image/6119034/M.png)


## Golden Rules

The MVC paradigm exists to separate View logic / state from Control logic / state.

**Do not:**

 * Use DOM mouse / touch event handlers to do anything other than set View state or call a View helper method (which may affect Model state).
 * Use any other event handlers (e.g. an XHR handler) to do anything other than set model or service state, or call a service helper method. 
 * Access View from Ctrl.
 * Access Ctrl from View.
 * Change Model state from View.output().
 * Render from Ctrl.simulate() or View.input() (making changes to a retained mode display from the latter is fine however).

...Bear these in mind because you'll have access to application.phaser.phase at all times so it is trivial to gain access to a View's associated Ctrl or vice versa.

**Do:**

 * Allow Ctrl and View to communicate via state set in the Model.
 * Read Model state from anywhere in View and Ctrl.
 * Write Model state from View.input() (never from output!) and anywhere in Ctrl.
 * Use the Application model instead of the Phase model when information persists throughout the lifetime of the application or when you need to pass state when changing from Phase to Phase.
 * Use Pointer to get access to the View under the Pointer position, rather than accessing the Pointer device itself (e.g. mouse); Pointer will provide local coordinates within that active View which is typically what's needed.
 * ([COMING SOON](https://github.com/ArcaneIngenuity/disjunction/issues/11)) Use `Periodiser`s to perform periodic updates to logic which you don't want to run every frame, but only every so often (say every N number of frames or every T seconds).

See [Multi-App-pages](Multi-App-pages) for further guidelines on using multiple disjunction apps running simultaneously in a page.