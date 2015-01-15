### Classes

Classes (in the OOP sense) in disjunction use the `class` attribute in the markup / configuration. In JS, this attribute is shared with CSS, which must be borne in mind, but provides no real limitations on what can be done with CSS, although it is important to note that CSS `id` should never be used except for disjunction framework purposes. If you need to drill down to a specific `CSS` element, instead specify in CSS your specific path using classes, for example `div.Abc > .root > .info {...}` (including app `class` to the element in question).

Classes are used to specify subclasses of the following for framework use: `Timer`, `Device`, `Service`, `Model`, `View`, and `Ctrl`.

### Packages

Packages in disjunction-js are simply objects containing further objects, typically used for organisation just as in the Java language.

Packages are also necessary when you need to make class names distinct between `App`s, in this way acting as namespaces. This is a necessity when working with [Parallel Apps](https://github.com/ArcaneIngenuity/disjunction/wiki/Parallel-Apps). So if you have two `Apps`, `Abc` and `Def` which both needed a `Ctrl` called `RootCtrl` while running side-by-side, you could specify the class name in the two `RootCtrl` definitions as `Abc.RootCtrl` and `Def.RootCtrl`, respectively, in order to avoid confusion that disjunction's `Builder` might otherwise experience when trying to instantiate your classes at load time. Note in this case that both _filenames_ could remain simply `RootCtrl.js`; since they would be under different `src` paths, there would be no confusion in this regard.

Note that there is no limit to the depth of packages. You could specify as many levels / "folders" as you desired, e.g. `a.b.c.d.e.f. ...` etc.

If you wish to specify a shortcut / base package name for an `App` in the configuration / markup, you can do so by setting the CSS `class` attribute on the appropriate `<app>` element. To use the example above, specifying `Abc` as your package name at the `App` level would allow you to specify just `Root` (`RootCtrl`) in your `<ctrl>` element's CSS `class` attribute, rather than having to specify `Abc.RootCtrl`.

### Constants

When using disjunction, two types of constants appear:

* framework constants
* user constants

The former are stored on the `disjunction.constants` object and can be examined there; they may also be placed on `window` if you set disjunction's load/compile-time `WINDOW_CONSTANTS` flag in Disjunction.js. These are used to describe `Device`s & `Service`s. Framework constants for these will automatically be created by disjunction's `Builder` at load time and are prefixed `DEVICE_` and `SERVICE_` respectively. So the mouse is retrieved by a numeric index stored in `disjunction.constants.DEVICE_MOUSE`. P.S. These may change in time to use string keys as for the `disjunction.apps` object, at which point framework constants, as such, will cease to exist in favour of string names set on each `Device` or `Service`.

The latter may be defined either on your app's namespace/package object (e.g. if you have `MyApp`, containing e.g. `MyApp.RootCtrl`, then you could also have `MyApp.MY_CONSTANT` (as many of these as you need).