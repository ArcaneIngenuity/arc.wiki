###Overview

`Strategiser`s are used to easily update an array of *independent* controllers running side-by-side. An example might be a `Ctrl` processing AI vs. another `Ctrl` that performs a completely unrelated task, like ray picking based on player mouselook. `Strategiser` frees the framework user from having to include large, complex, often nested conditionals in `Ctrl` code in order to allow such arrays of "parallel" `Ctrl`s to run.

###Usage

All you need to do is set up your independent (named) channels for `Strategiser` to use, give it the list of candidate `Ctrl`s for each channel, then set up the `Ctrl` classes for that channel such that they contain `mustStart()` and `mustStop()` methods that allow them to start and stop at the appropriate times determined by you; often, pairs of `Ctrl`s will share the same function for their start and stop conditions, since one will start as soon as another stops. As such (i.e. just as when manually running sub-`Ctrl`s) `Strategiser.update()` is called by some `Ctrl.update()`, usually but not always on an App's root-level `Ctrl`.

