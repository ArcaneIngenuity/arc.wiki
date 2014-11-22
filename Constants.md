When using disjunction, two types of constants appear:

* framework constants
* user constants

The former are stored on the disjunction.constants object and can be examined there; they may also be placed on `window` if you set disjunction's load/compile-time `WINDOW_CONSTANTS` flag in Disjunction.js. These are used to describe `Device`s & `Service`s. P.S. These may change in time to use string keys as for the disjunction.apps object, at which point framework constants will no longer exist.

The latter may be defined either on your app's namespace/package object (e.g. if you have `MyApp`, containing e.g. `MyApp.RootCtrl`, then you could also have `MyApp.MY_CONSTANT` (as many of these as you need).