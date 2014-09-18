## How do I write a simple application?

See [Home](Home).

## Why is my View not responding to input events (JS)?

The DOM element to which your View (containing the `input()` method in question) attaches may be missing a valid width or height and/or a valid `tabindex` attribute (i.e. a -1 value). This is a common default on elements like `<div>`s.

## I have a 3D model / bitmap. Where do I keep it -- Model or View?

If it's only ever used by the View, it should remain as part of the View's state. However, in some instances, a 3D model or a bitmap might be used for precise collision detection. In this case, it would be wiser to make it part of the Model, so that the Controller can access it. (For the bitmap, you might instead create a bitmask to be stored in the model for collision detection, while the source bitmap remains stored in the View.)

## Why forego the JS event model in favour of a loop-based model?

Common to all native real-time applications, developers must have access to an application loop which:

 # accepts input device state via the OS, at the current moment in time
 # updates the application state
 # refreshes the display according to new application state

In a loop of this sort (disjunction's), certain conditions are checked and certain actions taken as a result, on every loop iteration. This provides fine-grained control over *what* processing takes place *when* -- critical for a sanely-coded, lightweight real-time application.

However, in DOM JS there already exists a loop which we cannot access directly -- the event system loop which exists in browser-level code. In lower-level languages like C and Java, the OS or runtime environment instead provides critical information (such as input device state) synchronously -- i.e. in synchronisation with the application loop! -- on request.

In DOM JS, these two loops -- the event loop and our mandatory application loop -- may end up at odds due to a lack of synchronisation. Furthermore, event handlers are not a part of a loop-based programming model as they obscure code paths / flow within the context of the application loop (which is otherwise simple to follow). Event handler chaining / nesting is furthermore a well-recognised architectural issue in ECMAScript languages, leading to alternative patterns such as Promises, Signals and the like.

Another way of putting this: Disjunction's main loop mandates inherently synchronous processing; event handlers are the tail-end of asynchronous operations. Asynchronous operations may break ordering in a synchronous processing model. In order to maintain synchronicity and ordering, we must fire and handle events carefully within disjunction.

For the above reasons, disjunction captures and maps the results of input events (for example) to input state *before processing commences within our application loop to which we have access*.

With the DOM event loop no longer threatening synchronisation, we can work directly within the regular structure for real-time apps as described above.

Note that while disjunction does not (and cannot) entirely forego the event-based approach in DOM JS, it largely eliminates it by mapping e.g. network events to network service state, input events to input device state, and so on, each of which are then available by the start of each framework update.

P.S. An analogy may be drawn between the way a disjunction application reads device input state from the model, placed there beforehand as the result of DOM input events, and the way that your typical operating system kernel loop accesses network interface state, made available beforehand by your network interface device, which runs on its own discrete hardware timing loop from the CPU / OS.

## Why JS & C? Will other languages be supported?
In order to enable both rapid prototyping and high performance code from an easily-portable codebase.
*_HTML5 DOM JavaScript_* is the standard for the open web.

*PROS*
 
 # Cross platform deployment out of the box.
 # rapid prototyping / proof-of-concept creation as JS is memory-managed, interpreted, flexible
 # easy communications via HTTP, XHR, WebSockets etc. etc.
 # DOM-based UI creation
 # Rendering via WebGL, Canvas, or DOM
 # Communications via HTTP, HTTPS, XHR, WebSockets (client-server), RTC Data Channels (peer-to-peer)
 # Web Workers for multi-threaded applications
 # Many other useful, cutting-edge features.

*CONS*
 # performance
 # lack of low level of control, especially synchronised access to the DOM event loop

*_C11_* is a mature compiled language producing native binaries.

*PROS*
 # *extremely* high performance applications for *specific* devices.
 # as much control as is possible without writing Assembly code.
 # lightweight core means minimal ways to approach a task

*CONS*
 # syntactically demanding
 # core functionality tends to be quite low-level (can alleviate by using existing libraries)
 # foregoes ideas such as object orientation (while still being capable of such) and memory management in favour of control & performance.

Fortunately, though C lacks a rigid object-oriented structure (whether prototypal or classical), disjunction-C provides solid structure for the development of real-time applications.

While C & JS are hugely different, they do share the idea of a fairly flexible type system and lack of access control on members.

## Why not use Framework X? Why disjunction?

Disjunction is close to the metal. It makes a few very basic assumptions that a game written in native code (typically C or C++) would make. That is,

 * No opaque event systems. `Timeline`s replace events and are built atop / synchronised with disjunction's loop.
 * UI assumptions are absolutely minimal; mainly centring around having a focused view that interprets raw input based on context.
 * No built-in renderers (graphics or sound).
 * No built-in entity management -- since entities may number in the hundreds or thousands, control over how you implement your entities is crucial in terms of performance.
 * Open Input interface which you may extend for devices available on your platform.

Disjunction allows:
 
 * Clean Control and View concepts through MVC separation
 * Quick porting of client to server code (Model-Controller) without having to sift through client rendering code
 * Simple porting between C and JS (usually JS -> C, prototype to production) with easy change of rendering subsystem, since all View code is inherently separated out, the Ctrl / Model code can remain largely untouched.
 * Viewing an entire process / flow through Timeline logic.
 * Fine-grained optimisation where it counts.
 * Good general application structure in C without unnecessary overheads and complexity of e.g. C++.


## Is Disjunction restrictive in terms of implementing different types of games?
No. Disjunction is built to serve the needs of any sort of game design, from turn based to real-time to hybrid to loop-driven to UI-event-driven as well as hybrids of all of these. It makes no assumptions about timings, rendering, configuration or anything else for that matter. It really is just a barebones framework (the extensions each have a more speoific focus). It is also built to be easily ported across platforms, meaning it has been designed for even greater flexibility. If anything, the framework leaves a great many areas open to your interpretation of how to go about writing your game. So there will be times when you want to know what the recommended practice is within the framework, and that is part of what this FAQ tries to answer.

## Why are certain framework members public when they should be private or internal?

Disjunction is built primary for C & JS. Neither of these languages support the concept of access control on members.

## How fast is Disjunction? Will it slow my application down?

The framework itself is featherweight, and uses only the simplest of operations such as list/array access, and dictionaries/hashes where possible. So it should have an unnoticeable impact on your game's speed, and in fact may even speed things up since it follows best practices in timing and update logic. If you are seeing slowdowns, try playing with the update periods for your Controller and View. Generally one should be evenly divisible into another (e.g. 30ms/60ms, 100ms/25ms). It is important to note that Disjunction uses a fixed timestep, accumulate/consume approach to timing. So on platforms where inbuilt timers are irregular (eg. Flash), you may notice minute speedups and slowdowns.

In regards to the Disjunction Extensions, in particular the View extensions, these should run at a good speed, however the author makes no claim to being a master of optimisation and you are more than welcome to customise these classes or create your own for faster rendering.

## How do I use Disjunction to manage entities?

Disjunction leaves this up to you, as Entity processing depends on the data structures used to represent entities, which come in many different forms and have performance impacts which are left to you to decide.

## How can my entities act if they are only represented as data?

Entities really *are* only data. Functionality which they use (i.e. collections of functions/methods) is typically shared by one or more entities, so there is no need to repeat this logic in every instance of the entity. In fact to do so is wasteful of available memory.

In Disjunction, all logic which allows entities to do what they do (physics, AI, etc.) is kept centralised. This can either be as methods written directly in your Controller subclass, or in any of a series of separate helper classes, of your creation, which the Controller references. These methods can then be applied to each entity, and certain functions can be parameterised to run only on certain entities, based on their attributes (i.e. their model). This is a bit like using static methods, but avoids the numerous problems which statics can create. Neither the Controller nor any of it's helpers should hold state under any circumstances: all modifications to the game world should be written directly to the Model (to which helpers should have references).

This architecture encourages a [http://cowboyprogramming.com/2007/01/05/evolve-your-heirachy/ disjoint component-based entity system], where taxonomic restrictiveness through excessive inheritance is entirely avoided. All entities are processed in a single run (this can include everything from characters to trigger regions to particles) and are affected by the processing logic according to their individual attributes stored in their respective entity models.