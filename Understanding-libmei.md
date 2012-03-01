The ODD meta-schema language makes use of some grouping mechanisms to allow elements with similar functions to inherit similar attributes. For example, both the `note` and `rest` elements would need identical attributes for dealing with rhythmic values, while only `note` would need attributes for dealing with pitch values.

In LibMEI, these attribute groups are expressed as "mixins." Mixins on elements allow programmatic access to attribute getters, setters, and deleters. Let's look at a simple example. For this section we will refer to our doxygen documentation, just so you can get a feel for how it is organized.

```
[mei::Note](http://ddmal.music.mcgill.ca/libmei/docs/classmei_1_1_note.html)
```