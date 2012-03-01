# MEI Customization process

The core MEI schema is written using an XML "meta-schema" language developed by the Text Encoding Initiative. "ODD," or "One-Document-Does-it-all" allows developers to create formal rules for the encoding language (MEI or TEI) but also provides the ability to supply the documentation inline with the rules.

Once these rules and documentation are in place, the Roma processor can be used to generate a formal XML Schema language (RelaxNG, W3C Schema, i.e., XSD, or DTD) RelaxNG is the preferred schema language for validating MEI-encoded files. Roma may also be used to generate HTML or PDF documentation for the schema.

One further advantage to using ODD is the idea of customizations. Roma requires two ODD-encoded files: A "source" containing all possible element and attribute definitions separated into logical modules (e.g. MEI.mensural for mensural notation, MEI.neumes for neume notation, etc.), and a "customization" which defines which modules should be in the resulting XML schema and documentation. MEI comes with a default customization which turns on all modules.

Also included in this customization process is the ability to define new elements or attributes, or even re-define existing elements and attributes in the source. Adding a new type of music notation to MEI would simply require a customization file that defines the logic for that specific type of notation. See, for example, [an existing customization file](http://mei-incubator.googlecode.com/svn/solesmes/solesmes.xml) for defining a new approach to neume notation. How this works is beyond the scope of this document, but it is important to know that this exists.

# Generating a custom libmei library

Libmei ships with experimental support for this source and customization process. The parseschema2.py script in the tools/ directory allows developers to supply an MEI source and customization file and the script will generate custom C++ code that defines explicit classes for each element in MEI, and getters and setters for every attribute defined on them.



# Adding new languages