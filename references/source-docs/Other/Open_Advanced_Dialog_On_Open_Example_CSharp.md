# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Open Advanced Dialog on Document Open Example (C#)

This example shows how to display an advanced dialog box before opening a
document.

//----------------------------------------------------------------------  
// Preconditions: Verify that the specified model document to open exists.   
//   
// Postconditions:   
// 1.
Displays the Configure Document dialog box before the model  
//    document opens.

// 2.
Click **OK** to close the dialog box.  
// 3.
Close the document without saving.   
//---------------------------------------------------------------------------

using SolidWorks.Interop.sldworks;

using SolidWorks.Interop.swconst;

using System;

    partial
class SolidWorksMacro

    {

        public
void Main()

        {

            ModelDoc2
myDoc = default(ModelDoc2);

            DocumentSpecification
openDocParams = default(DocumentSpecification);

            openDocParams
= (DocumentSpecification)swApp.**GetOpenDocSpec**("C:\\Users\\Public\\Documents\\SOLIDWORKS\\SOLIDWORKS 2018\\samples\\tutorial\\motionstudies\\valve\_cam.sldasm");

            openDocParams.DocumentType
= (int)swDocumentTypes\_e.swDocASSEMBLY;

            openDocParams.InteractiveAdvancedOpen = true;

            myDoc
= swApp.**OpenDoc7**(openDocParams);

        }

        public
SldWorks swApp;

    }