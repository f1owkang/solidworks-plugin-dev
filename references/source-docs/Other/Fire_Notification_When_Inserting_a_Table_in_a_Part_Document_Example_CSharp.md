# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Fire Notification When Inserting a Table in a Part Document Example (C#)

This example shows how to fire a notification when a table is inserted in a part document.

//---------------------------------------------------------------  
// Preconditions:  
// 1. Open a part document.  
// 2. Verify that the **Tools > Options > System Options
>**//    **Stop VSTA debugger on
macro exit** check box is not selected.  
// 3. Run this macro (press F5).  
// 4. Click **Insert > Tables > Bill of Materials**.  
// 5. Click **OK** in the Bill of Materials PropertyManager
page and  
//    click **OK** again.  
//  
// Postconditions:  
// 1. Displays a message box informing you
that a table  
//    will be inserted in the part.  
// 2. Click **OK** to close the message box.  
//   
NOTE: Check the taskbar for the message box if you don't   
//    see it.  
// 3. Click to place the table.  
// 4. Stop the debugger.  
//---------------------------------------------------------------  
using
SolidWorks.Interop.sldworks;  
using
SolidWorks.Interop.swconst;  
using
System;  
using
System.Diagnostics;  
using
System.Collections;  
using
System.Windows.Forms;  
namespace
TableInsertNotification\_CSharp.csproj  
{  
    partial
class
SolidWorksMacro  
    {  

        public
PartDoc
swPartDoc;  

        public
void
Main()  
        {  

            ModelDoc2
swModel = default(ModelDoc2);  

            swModel = (ModelDoc2)swApp.**ActiveDoc**;  

            // Set up event   
            swPartDoc = (PartDoc)swModel;  
            AttachEventHandlers();  
        }  

        public
void
AttachEventHandlers()  
        {  
            AttachSWEvents();  
        }  

        public
void
AttachSWEvents()  
        {  
            swPartDoc.InsertTableNotify += 
this.swPartDoc\_InsertTableNotify;  
        }  

        private
int
**swPartDoc\_InsertTableNotify**(TableAnnotation
TableAnnotation, int
TableType, string
TemplatePath)  
        {  
            MessageBox.Show("A
table will be inserted. Title: " +
TableAnnotation.**Title** + ", Type:
" + TableType + 
", and Template path: "
+ TemplatePath);  
            return
0;  
        }  

        public
SldWorks
swApp;  

    }  
}