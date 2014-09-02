**Phase** - sometimes called a "game state" or "screen", it represents a distinct operation mode of your application. Examples might be Menu, Lobby, Play, GameOver, Settings. Each of these parts of the application operates differently; for instance, GameOver need not process gameplay logic. Thus we are only ever in a single Phase at a given time, known as the _current_ Phase.

**Tick** - a single iteration of all simulation and rendering logic. Also known as a framework or global update. Ticks / updates collectively form the game / simulation loop / cycle.

**Simulation** - (Modification of) The world state, sometimes known as "game state" or "data model". Model and Controller make up the state and its means of modification, respectively. Simulation / world state is specifically *not* state that is purely related to rendering (render state).

**Rendering** - Instructions by which the simulation Model is represented via the display. Rendering is performed by Views, and any minor associated state is held within those Views.

**(data) Model** - Holds the definitive state of the world. Models are typically serialisable to be transferred over network or saved onto disk .

**Mission critical data (MCD)** - What needs to go in your model. It's data that is critical to restoring an application's state fully, either locally e.g. via savegame files, or remotely e.g. loading in a floor layout from a webserver, for a real-time floor-planning simulation. Caveat emptor: Anything aside from MCD is unnecessary bloat on your Model.

**Controller** - That logic which modifies the world state / simulation state / Model exclusively. There is only one Controller per state, which may delegate control to helper functions in resolving the current cycle.

**View** - That logic which only reads from the model in order to display a representation of the simulation. View may also secondarily contain some state to help it render, but most state should be maintained in the model. Unlike Controllers, each view may have subviews which are recursively called to initialise and update when their parent View is called to do so. These are called (and thus rendering occurs) in breadth-first search order, to ensure correct overlay ordering; however, for the purposes of capturing view interations, the reverse of this order should be used, such that upper overlays take precedence. (For this reason, BFS traversal is performed before rendering or interactions, and stored as a list for traversal forward or backward for the necessary activity: rendering or interactions processing.)

**Compound View** - A View with children that may be recursively updated on their parent's update.

**Nested View** - A child View of another View.

**Update (function)** - the update (function) of a specific Controller.

**Output (function)** - the function in a View which performs rendering or otherwise modifies a retained mode display to reflect changes to model and view-related state.

**Input (function)** - the function in a View which translates inputs into Model state.

**Framework update** - This is the app-wide update tick. This generally refers to the Phase-specific user code that is called to process input (View), simulate the world (Ctrl) and render the scene (View).

**Global update** - see framework update.