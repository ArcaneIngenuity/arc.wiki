`App`s exist to allow disjunction to encapsulate all necessary state for a given application, and perform starts, stops, updates, disposals as well as to use application-independent timing for each app currently running (see [Parallel Apps](https://github.com/ArcaneIngenuity/disjunction/wiki/Parallel-Apps)). `App` cannot be extended.

`Ctrl`s contain your app logic which affects the state of the world. To do this, it takes current input (as provided by the framework on a per-update basis) and the current state of the `Model`, and uses your custom logic (in `update()` or helper functions which it calls) to update the `Model` to a new state. For a more advanced way of using `Ctrl`s side-by-side, see [Parallel Ctrls using Strategiser](https://github.com/ArcaneIngenuity/disjunction/wiki/Parallel-Ctrls-using-Strategiser).

`View`s have one purpose only and that is to render a scene by reading `Model` state. They should never change the `Model`.

`Service`s serve several functions:
* provide a proxy layer between event-based model and loop-based model. Examples include JS (many events) and C where e.g. we are using an event-based windowing system such as those found in modern OSs.
* provide completely uninterrupted "batch" style processing, as opposed to discrete, fixed timestep game-loop processing as is native to disjunction, e.g. when a worker thread is spawned to calculate some series of values as rapidly as possible with the results to be returned correctly into disjunction's `Model`.
* deal with situations where the line between `Ctrl` and `View` processing blurs, e.g. when using a bitmap asset for collision detection.... this simply avoids "sullying" either `View` or `Ctrl` with calls that are possibly inappropriate (in the MVC sense).
* Any sort of processing, really, that is a singleton which is to be globally accessible (bearing in mind that disjunction does not make a big fuss about classical OOP access control due to it's being based on C & JS).