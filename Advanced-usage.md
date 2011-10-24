# MEI Customization process

The core MEI schema is written using an XML "meta-schema" language developed by the Text Encoding Initiative. "ODD," or "One-Document-Does-it-all" allows developers to create formal rules for the encoding language (MEI or TEI) but also provides the ability to supply the documentation inline with the rules.

Once these rules and documentation are in place, the Roma processor can be used to generate a formal XML Schema language (RelaxNG, W3C Schema, i.e., XSD, or DTD) RelaxNG is the preferred schema language for validating MEI-encoded files. Roma may also be used to generate HTML or PDF documentation for the schema.

One further advantage to using ODD is the idea of customizations. Roma requires two ODD-encoded files: A "source" containing all possible element and attribute definitions separated into logical modules (e.g. MEI.mensural for mensural notation, MEI.neumes for neume notation, etc.), and a "customization" which defines which modules should be in the resulting XML schema and documentation. MEI comes with a default customization which turns on all modules.

Also included in this customization process is the ability to define new elements or attributes, or even re-define existing elements and attributes in the source. Adding a new type of music notation to MEI would simply require a customization file that defines the logic for that specific type of notation. See, for example, [an existing customization file](http://mei-incubator.googlecode.com/svn/solesmes/solesmes.xml) for defining a new approach to neume notation. How this works is beyond the scope of this document, but it is important to know that this exists.

# Generating a custom libmei library

Libmei ships with experimental support for this source and customization process. The parseschema2.py script in the tools/ directory allows developers to supply an MEI source and customization file and the script will generate custom C++ code that defines explicit classes for each element in MEI, and getters and setters for every attribute defined on them.

This experimental interface will be further developed to provide explicit type support for elements, as well as a means of providing a more "musical" interface for working with MEI files. For example, it will be possible to extract all elements that are part of a tie group, or provide the ability for every note to know which measure, voice or staff it is on. 

There is still a lot of work to be done on this interface, which is why it is marked experimental. The core of libmei is largely stable, and if you chose to use this it will not affect your ability to use the more advanced interface later.

# Mixins and Modules and Methods, Oh my!

In order to reduce duplication, ODD (and by extension, MEI) allows you to define attribute groups that provide a preset selection of defined attributes for a number of elements. For example, the `note` and `rest` elements both need the same support for a rhythmic class of attributes, but only `note` needs it for pitched attributes. These attribute classes are defined in the MEI ODD source.

When parsing these attribute groups out to a computer language, we needed to provide the ability to access these attribute groups and define getters and setters for them. We do this through a mixin model, where attribute groups are defined as a mixin, and elements that belong to that attribute group set these mixin as class variables on the element object. See, for example, the [definition of the Note class](https://github.com/DDMAL/libmei/blob/master/src/modules/shared.h#L1308).

# Adding new languages

By default, libmei ships with a single language generator for C++. However, it will be possible to define new language generators. The parseschema2.py script is responsible for parsing the ODD schema out into a more usable data structure, while the Python modules in the langs/ directory define how these modules should be written out. Python support is planned for the near future.