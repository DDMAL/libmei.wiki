The following annotated code provides some examples of how to use libmei.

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

