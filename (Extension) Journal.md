###Overview

Model members, in particular primitive values, often need some association with their previous value (i.e. the value they had in the last framework update) in order for us to compare and see whether changes have occurred. This is due to the loop-based approach taken by disjunction, different from event-based processing where a change immediately triggers a series of function calls.

In order to store the last value (and possibly values from even earlier global updates), we use Journals. A Journal consists of an array (of predefined length) of entries with entries 0..n being newest to oldest entry, respectively. Journals are specified either on the Model (Application or Phase) either in it's constructor or in Ctrl.start(). Why not just call them arrays? Because Journals also consist of associated, framework-defined logic for operating on these arrays.

Journals supply a means by which we can loop through large quantities of changing values and check whether these have changed, rather than writing each explicit conditional, line by line, thus cluttering function space.

Journals provide a more semantic means of doing things like:

`if (a1 != a2) //a's value has changed`

to

`if (a.justChanged())`

Another example might be 

`if (a.delta > deltaThreshold)`

instead of

`if (a1 - a2 > deltaThreshold)`

###Usage

Journal arrays are automatically updated by disjunction to shift all older values back before any new changes can be made to current value (which is always element zero [0] in the array). The array is the journal: It is a history of values that goes back N frames, where N is the size of the journal specified when it is created. Under most circumstances, we use N=2, since we only need to know the current and last values in order to detect a change; however, in certain circumstances, it can be useful to create longer journals where an ongoing history is required. Disjunction supplies some standard methods to enable easy comparison between journal values in order to quickly determine both whether a change has occurred between frames p & q, and for numeric members, what the delta was. See API docs or `disjunction.extensions.Journal` for more.