Disjunction is a lightweight framework for real-time games, apps and simulations development. It exists primarily for JS and C usage; other languages may later be supported.

The JS version allows for rapid prototyping, while the C version supplies native platform performance & control. The framework is structured to allow easy manual porting between these languages.

Disjunction implements several other conveniences for the real-time applications developer:

* Keeps application model state & associated logic separate from renderer state * rendering logic (MVC) - minimise tightly-coupled, brittle code.
* Timing and synchronisation are handled flexibly, effectively and transparently.
* Allows application logic phasing via strategy-like Ctrls that encapsulate process lifetime 
* Provides minimal useful structure while maintaining performance benefits and synchronisation / ordering.
* (JS) DOM JS's event-based programming model to the loop-based familiar to real-time applications developers; no more callback hell.

You may wish to view the quick [Terminology](Terminology) guide.

Use the [interactive class diagram](http://www.gliffy.com/go/publish/6102142) to learn about disjunction's architecture.

![disjunction class diagram](http://www.gliffy.com/go/publish/image/6102142/M.png)

(diagram is obsolete - no more Phase / Phaser)

## Why & How

**MVC** A tried, proven approach to eliminating one of the most common areas of confusion when visual applications writing code - are we dealing with control/business logic, or rendering logic? This approach is less common in real-time applications, and so these concerns are conflated into a single class or function. Disjunction uses MVC to eliminate the potential for problems related to confounding control and rendering logic.

**Loop control over events** By default, DOM JS is an event-driven language / platform. Events are useful for certain systems - notably form-based, UI-centric applications like most web apps that JS was initially introduced to support; however, even within this traditional remit, complaints have often been heard around the woes of daisy chaining event listeners / handlers in user code. With the notable advent of real-time processing technologies to the JS fold in recent years (WebGL and requestAnimationFrame to name just a couple), a schism becomes apparent between the opaque, browser-internal loop on which the event system is run, and the explicit loops used for control and rendering logic in user code. A complex real-time application needs a single loop where we as the user can carefully order actions that take place based off of existing state.

**MVC meets loop control** The latter aspect (loop-based processing) becomes even more critical once we introduce the former (MVC) as our primary [separation of concerns](http://en.wikipedia.org/wiki/Separation_of_concerns). Since Controller and View code operate off the same state many times per second, and that changes to this state occurs off a primary loop, we absolutely must ensure that both View and Control run off that very same processing loop (i.e. avoiding the event system's loop), transparently. Without this, code-flow rapidly becomes obscure as user code loops and event system attempt to perform their tasks at the correct times. For trivially real-time apps, this is less of an issue.

**A real world example** Consider a conveyor belt on a production line. A worker stands somewhere along the belt, picking up and checking parts for defects as they come down the line. The workers' hands and mind work at the same rate as the belt brings parts past. If the worker does not pick up and examine parts fast enough, then parts that are possibly defective will pass the worker and continue into the production process. If the worker moves a hand to pick up an object at the wrong time, they will miss the part and it will be too late to try again. Finally, if the lunch bell goes off while parts are still coming down the line, there will be a problem. In this example, the belt is the Controller, the worker the View, and the lunch bell an event. It is clearly critical that these are all correctly synchronised.

In disjunction, events become state at the same rate as Control & View logic write and read that state. Thus, all is synchronised.

## Disjunction

The Disjunction object is a globally-accessible singleton which contains:

* Framework-level ServiceHub with any available services.
* Framework-level Model (uncommonly used;useful for transferring state between Apps running in parallel)
* DeviceHub and its I/O devices.
* Timer which is the basis of disjunction's loop.
* More than one App instance (running simultaneously if desired).


## App

The App is the core of all disjunction's processing.

There are two ways to create the App at present:

* Set up the App structure as markup (HTML, XML) for use by the AppBuilder - RECOMMENDED
* Manually create App with its associated Timer, Services, Inputs and Models, Views and Controllers.

Our instance of App contains:

* Application-level ServiceHub with any available services.
* Application-level Model (for optional use), which may be used both for data that is general to all Phases, or that we wish to pass between Phases when changing phase.

## Ctrls (Controllers)

Ctrls in disjunction are specialised strategies that encapsulate the start, duration and end of a processing task. Ctrl does this based off of changing conditions in the data Model, making it an extremely powerful pattern. It is Ctrls that update the data Model, and thus the simulation state, which your Views will render.
The most fundamental Ctrl, the root Ctrl for a given App, handles the task of running the App, i.e. modifying the data Model as appropriate. In fact, the root-Ctrl is all that's needed... but Sub-Ctrls may be tasked with the sub-tasks needed to perform this higher level task... and so on. Thus, Ctrls in a complex App form a tree. Examples uses of a sub-Ctrl might include creating and simulating an AI when a player character enters a new area, stays in the area, and then leaves it (destroying the AI); or the beginning, duration, and end of dragging an object in an editor application. Ctrls are _loop-synchronised_, have a _well-defined lifetime_, and _supercede_ the traditional concept of events. They group, in a single class / module, code that denotes the beginning, duration, and end of a processing task, by modifying the data Model. We override Ctrl (at minimum, the root Ctrl for an App) with custom methods to start, stop and update it's given process (series of Model state changes) after Input has been translated into the data Model for use by the App, but before rendering takes place. See the optional [Strategiser](Strategiser) for more information on easily managing the running of sub-Ctrls.

## Views
View(s) render different elements as a hierarchy. Each App contains a single root View (which tends to represent the whole screen for that Phase), the root View may further contain subviews, and so on, creating a View tree similar to the concept of a scenegraph. Disabled Views do not render even though they remain in the View tree. Each View may react pprimarily to Application/Phase Model state, and secondarily to View state (which tends to be ephemeral) in order to render itself. Override View with custom methods and data members to handle rendering the View after the Ctrl simulates the world.

## (JS) Disjunction's loop vs. DOM events

See an [FAQ#Why_forego_the_JS_event_model_in_favour_of_a_loop-based_model? introduction] to the fundamental conflict between an event- and a loop-based processing model. Disjunction is inherently synchronous; event handlers are the tail-end of asynchronous operations. Asynchronous ops may break ordering in a synchronous processing model. In order to maintain synchronicity, we must handle events correctly within disjunction.

Given their ubiquity, it is impossible to move away from JS events completely. With disjunction, we need things to happen in an orderly fashion and it is crucial to maintain readable, linear code-flow (which event handlers break); so where may we initiate asynchronous calls and delegate event handlers for these?

| *Initiate async call* | *in method* | *Note* |
|-----------------------|-------------|--------|
| YES  | Ctrl.start | |
| NO  | Ctrl.simulate | Obscures code flow, confounds ordering |
| NO | Ctrl.finish| Event will never be handled |
| YES  | View.start | |
| NO  | View.output | Rendering should not be generating events |
| NO  | View.finish | Event will never be handled |
| YES  | Service methods | Store state for most asynch ops |

...simulate(), output() and finish() should not contain async calls or set up handlers for such.

So when when we do need to handle events, how should we do this?

* Handling DOM mouse events on DOM elements that product such, e.g. buttons, sliders, scrollbars, should be done by a custom function on the containing View (accessible via event.target.view).
* Other event handlers tend to be results of XHRs, webservice calls, !WebSockets communications, disk access, etc. In such cases it is a good idea to encapsulate the handlers in a Service devoted to that particular purpose. These handlers should store event results as part of the service state, which Views and Ctrls may access when needed.

Lastly, where event handlers are needed, it is a good idea not to nest them, instead making them separate methods on your service and chaining them (using ES5's bind functionality as seen in examples). This, however, is more of a suggestion that a mandate.


## Journalling data (optional)

Model data members often need some association with their previous value (i.e. the value they had in the last framework update) in order for us to compare and see whether a change has just occurred. This is due to the loop-based approach taken by disjunction, different from event-based processing where a change immediately triggers a series of function calls.

In order to store the last value (as well as values from even earlier global updates), we use what is called model journalling. Model journalling consists of specifying certain special arrays of predefined length and type on the Model (Application or Phase) either in the Model's constructor or Ctrl.start(); these arrays are automatically updated by disjunction to shift all older values back *before* any new changes can be made to *current* value (which is always element zero [0] in the array). The array is the journal: It is a history of values that goes back N frames, where N is the size of the journal specified when it is created. Under most circumstances, we use N=2, since we only need to know the current and last values in order to detect a change; however in certain circumstances, it can also be useful to create longer journals where an ongoing history is required.

Model also supplies some standard methods to enable easy comparison between journal values in order to quickly determine both whether a change has occurred, and for numeric members, what the delta was.


## Order of Processing

The following occurs on every timer tick / framework update, for the current Phase:

1. get raw input state (framework) / store DOM events in model (user code)
2. update model journals
3. controller simulation using up-to-date Model state
4. render Views recursively from root View down using up-to-date Model state

See the [interactive flow diagram](http://www.gliffy.com/go/publish/image/6119034).

![disjunction flow diagram](http://www.gliffy.com/go/publish/image/6119034/M.png)
(diagram is obsolete)

## Golden Rules

The MVC paradigm exists to separate View logic / state from Control logic / state.

**Do not:**

 * Use DOM mouse / touch event handlers to do anything other than set View state or call a View helper method (which may affect Model state).
 * Use any other event handlers (e.g. an XHR handler) to do anything other than set model or service state, or call a service helper method. 
 * Access View from Ctrl.
 * Access Ctrl from View.
 * Change Model state from View.output().
 * Render from Ctrl.simulate().

...Bear these in mind because disjunction provides open access to framework internals, such that you are not prevented from getting access to the "wrong" elements from the "wrong" places!

**Do:**

 * Allow Ctrl and View to communicate via state set in the Model.
 * Read Model state anywhere in View and Ctrl.
 * Write Model state anywhere in Ctrl.
 * Update display state in View.
 * Use Pointer to get access to the View under the Pointer position, rather than accessing the Pointer device itself (e.g. mouse); Pointer will provide local coordinates within that active View which is typically what's needed.
 * ([COMING SOON](https://github.com/ArcaneIngenuity/disjunction/issues/11)) Use `Periodiser`s to perform periodic updates to logic which you don't want to run every frame, but only every so often (say every N number of frames or every T seconds).

See [Multi-App-pages](Multi-App-pages) for further guidelines on using multiple disjunction apps running simultaneously in a page.