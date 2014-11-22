`Strategiser`s are used to easily update an array of *independent* controllers running side-by-side. An example might be a `Ctrl` processing AI vs. another `Ctrl` that performs a completely unrelated task, like ray picking based on player mouselook. `Strategiser` handles this for you, allowing you to avoid having to include large, complex, often nested conditionals in `Ctrl` code in order to allow such arrays of "parallel" `Ctrl`s to run.

As such (i.e. just as when manually running sub-`Ctrl`s) `Strategiser.update()` is called by some `Ctrl.update()`, usually but not always on an App's root-level `Ctrl`.

