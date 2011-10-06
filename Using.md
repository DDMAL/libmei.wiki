The following annotated code provides some examples of how to use libmei.

# Reading a file in

```c++
#include <mei/xmlimport.h>
#include <mei/meidocument.h>
#include <iostream>
#include <string>
#include <vector>

using std::string;
using std::vector;
using std::cout;
using std::endl;

/* MEI Objects are namespaced */
using mei::MeiDocument;
using mei::XmlImport;

int main(int argc, char **argv) {
    const char* fin = argv[1];
    // Read in a file from an MEI file
    MeiDocument* d = mei::XmlImport::documentFromFile(fin);
    
    // One internal representation of the MEI file is of a flattened 1-dimensional
    // array of elements. This makes it very easy to iterate through all the elements
    // and do lookups.
    vector<MeiElement*> flat = d->getFlattenedTree();
    
    // This code simply spits out the element name and its ID.
    // It is important to note that libmei will assign an ID to elements that do not
    // already have one. It will generate them on import as a UUID (to eliminate the possibility
    // of ID collision), but it will preserve any existing IDs.
    for (vector<MeiElement*>::iterator iter = flat.begin(); iter != flat.end(); ++iter) {
        cout << "Element: " << (*iter)->getName() << " with ID " << (*iter)->getId() << endl;
    }
    
    return 0;
}
```

# Creating an MEI Structure and exporting to XML

In this example, pay special attention to how the values of tags are set. Libmei provides a different method of dealing with text nodes than libxml2 by using values & tails, rather than simple text child nodes. The general pattern is:

`<tagname attr="value">Tag value text <childnode>child value</childnode> childnode tail text</tagname>`

That is, any text that appears after a child node is stored in the "tail" of that child node. This is shown in the paragraph/date section of the example below.

```c++
#include <mei/xmlexport.h>
#include <mei/meidocument.h>
#include <mei/meielement.h>
#include <string>
#include <vector>

using std::string;
using std::vector;
using mei::MeiDocument;
using mei::MeiElement;
using mei::XmlExport;

int main(int argc, char **argv) {
    MeiDocument *d = new MeiDocument();
    
    /* create the MEI Elements. IDs will automatically be assigned */
    MeiElement *mei = new MeiElement("mei");
    MeiElement *meiHead = new MeiElement("meiHead");
    mei->addChild(meiHead);
    
    MeiElement *fileDesc = new MeiElement("fileDesc");
    MeiElement *titleStmt = new MeiElement("titleStmt");
    fileDesc->addChild(titleStmt);
    MeiElement *title = new MeiElement("title");
    titleStmt->addChild(title);
    
    MeiElement *encodingDesc = new MeiElement("encodingDesc");
    MeiElement *projectDesc = new MeiElement("projectDesc");
    encodingDesc->addChild(projectDesc);
    MeiElement *p1 = new MeiElement("p");
    projectDesc->addChild(p1);

    p1->setValue("Transcoded from a MusicXML version 1.0 file on\n");
    MeiElement *date = new MeiElement("date");
    date->setValue("2010-04-28");
    date->setTail(" using an XSLT stylesheet (2mei v.\n2.2.3).");
    p1->addChild(date);
    
    meiHead->addChild(fileDesc);
    meiHead->addChild(encodingDesc);
    
    d->setRootElement(mei);
    
    XmlExport::meiDocumentToFile(d, argv[1]);
    
    return 0;
}

```

The XML output should look something like this: 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mei xmlns="http://www.music-encoding.org/ns/mei" xml:id="m-1eaa95fa-2b63-414c-afbd-68ea6fdfe0af" meiversion="2011-05">
  <meiHead xml:id="m-8c80ecae-33f1-4a97-8446-93e61bd5939c">
    <fileDesc xml:id="m-acfd82ad-2c18-436a-a2a2-8d1ab932f826">
      <titleStmt xml:id="m-560a11e1-b9a1-488a-af09-d1775c88083e">
        <title xml:id="m-92bd7e3d-e8d3-4cf4-991e-8edc745c79e3"/>
      </titleStmt>
    </fileDesc>
    <encodingDesc xml:id="m-adc1ab89-bdc1-488e-b531-e7a362329d9a">
      <projectDesc xml:id="m-411d96bd-3ed5-461d-bc15-25c00080830e">
        <p xml:id="m-2f993687-5d3a-4b64-b23d-5012113fe8ac">Transcoded from a MusicXML version 1.0 file on
<date xml:id="m-10769b62-059f-4eb6-ba12-ab94b6549e30">2010-04-28</date>using an XSLT stylesheet (2mei v.
2.2.3).</p>
      </projectDesc>
    </encodingDesc>
  </meiHead>
</mei>
```

# Alternate method for creating MeiElement objects

libmei has a factory method for creating MeiElement objects directly from a string name. This factory method will raise an exception ("ElementNotRegisteredException") if you attempt to create an element that does not have a valid MeiElement name.

Here are a couple abbreviated examples of how it might be used:


# Traversing MEI structures

To assist in parsing out musical structures from MEI, libmei provides means of traversing through the structure. This assists in finding context (e.g., what measure or voice a note is on), or dealing with element ranges (finding all objects between a startid and endid).

Here are a couple examples to illustrate this:

# Further reading

These examples deal with the core functionality of libmei. For more reading about the more advanced, but still experimental element system, see our section on [[Advanced usage]].


