**(This is a JS-only feature.)**

A multi-App page is a webpage that embeds several different disjunction `App`s running side-by-side. Outside of any performance concerns which may arise -- and which will need to be handled in client code -- there are a few additional considerations. Multi-app pages:

* Must give a unique CSS `id` to each individual App to be used in the page. This should be the name of the app, capitalised (in order to gel with the naming conventions noted below).

* Must use namespaces for each App (the name of the App itself in lower case is recommended); declare your classes as `window.MyAppName.MyCtrl` or `window.MyAppName.MyView`; declare your instances `window.MyAppName.app` with all other instances accessible through the `app` instance. This ensures that even if you have classes and constants identically-named in multiple applications, there will be no conflicts between them. (Namespaces remain optional for single-App pages.)

* Share a `Timer` for reasons of efficiency and sanity. This should be declared on page load as follows: `var apps = (new AppBuilder()).buildByIds(['AppOne', 'AppTwo']); (new TimerWhatever(apps)).start();`

* Tend to embed each App in DOM elements *not* controlled by disjunction. Thus it is very important to make sure that your coordinate systems and transforms are correct, whether in 2D or 3D, i.e. you will need to ensure that any `View` code takes into account its ancestors' respective positions onscreen. As always, use `Pointer` rather than the input device it wraps, since it will supply accurate position _within_ the element under the `Pointer`, as opposed to the global window position; [Element.getBoundingClientRect()](https://developer.mozilla.org/en-US/docs/Web/API/Element.getBoundingClientRect) can solve other problems by getting the absolute position of any disjunction DOM element in the window, irrespective of any non-disjunction element(s) it is contained in. 

* Can be communicated with by the master page logic simply by getting access to a `Service` via `window.MyAppName.app.services`; remembering that `Service`s work as proxies for events to enter disjunction's `Model` state, and that they have methods which can be called from outside. This simply means that `Service`s may be used just as you would any typical, non-disjunction helper class.