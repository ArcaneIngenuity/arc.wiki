Models provide the state that disjunction's apps' Controllers & Views use to fundamentally represent the application, and thus to make it operate.

There is a framework-level Model (`disjunction.model`) and a model per App(`app.model`). Usually, the latter is used.

### (JS) Disjunction's loop vs. DOM events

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