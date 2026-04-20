# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Get Version History of Future Version Document Example (C#)

This example shows how to get the version history of a future version document.

//----------------------------------------------------------------------------

// Preconditions:   
// 1. Copy a future version part document to this macro's directory.   
// 2. Replace *Part1.sldprt* in the macro with
the name   
//    of your future version part.  
// 3. Open an Immediate window.   
//   
// Postconditions:    
// 1. Does not throw swFileLoadError\_e.swFutureVersion.  
// 2. Inspect the Immediate window for the version history of the document.  
//
---------------------------------------------------------------------------  
using
Microsoft.VisualBasic;  
using
System;  
using
System.Collections;  
using
System.Collections.Generic;  
using
System.Data;  
using
System.Diagnostics;  
using
SolidWorks.Interop.sldworks;  
using
SolidWorks.Interop.swconst;  
using
System.Runtime.InteropServices;  

namespace
IsFutureVersion\_CSharp.csproj  
{  
    partial
class
SolidWorksMacro  
    {  

        public
void Main()  
        {  
            ModelDoc2
swDocument = default(ModelDoc2);  
            ModelDocExtension
swExtension = default(ModelDocExtension);  
            int
lErrors = 0;  
            int
lWarnings = 0;  
            int
lOptions = 0;  
            string
strFileName = null;  
            object[]
vVersionHistory = null;  
            string
strBaseVersion = null;  
            string
strCurrentVersion = null;  
            string
strHotFixes = null;  
            string
strRevisionNumber = null;  
            int
lDateCode = 0;  
            string
strFormatVersion = null;  

            strFormatVersion = swApp.**GetLatestSupportedFileVersion**().ToString();  

            strRevisionNumber = swApp.**RevisionNumber**();  
            swApp.**GetBuildNumbers2**(out
strBaseVersion, out
strCurrentVersion, out
strHotFixes);  
            lDateCode = swApp.**DateCode**();  

            Debug.Print("Format
version = " + strFormatVersion);  
            Debug.Print("RevisionNumber
= " + strRevisionNumber);  
            Debug.Print("BaseVersion    =
" + strBaseVersion);  
            Debug.Print("CurrentVersion
= " + strCurrentVersion);  
            Debug.Print("HotFixes      
= " + strHotFixes);  
            Debug.Print("DateCode      
= " + lDateCode);  

            swDocument = (ModelDoc2)swApp.**ActiveDoc**;  

            if
((swDocument == null))  
            {  
                strFileName = swApp.**GetCurrentMacroPathFolder**() +
"\\*Part1.sldprt*";  
                lOptions = 0;  
                lOptions = lOptions | (int)swOpenDocOptions\_e.swOpenDocOptions\_Silent;  
                swDocument = swApp.**OpenDoc6**(strFileName, (int)swDocumentTypes\_e.swDocPART,
lOptions, "",
ref lErrors,
ref
lWarnings);  
                Debug.Print("lErrors
= " + lErrors);  

                // Starting with SW2012
SP5, loading future file versions   

// is supported, so the future version error
no longer occurs.  
                Debug.Print("  future
version error = " + ((lErrors & (int)swFileLoadError\_e.swFutureVersion)
== (int)swFileLoadError\_e.swFutureVersion));  
                Debug.Print("lWarnings
= " + lWarnings);  
            }  

            if
((swDocument == null))  
            {  
                Debug.Print("No
model");  
                return;  
            }  

            strFileName = swDocument.**GetPathName**();  
            Debug.Print("File
= " + strFileName);  
            swExtension = swDocument.**Extension**;  

            // The version history of a
future version document is the same   
            // as that of the part/assembly template
that is used to load it  
            //
into the older version of SOLIDWORKS. IModelDoc2::VersionHistory  
            // returns the
version history of the part template,  
            //
not the version history of the future version document.   
            // Get the version
history of a future version document from   
            // its file on disk using SldWorks::VersionHistory.  

            Debug.Print("Is
future version = " + swExtension.**IsFutureVersion**());  

            if
((!(swExtension.**IsFutureVersion**() == 
false)))  
            {  
                vVersionHistory = (object[])swApp.**VersionHistory**(strFileName);  
                if
(((vVersionHistory != null)))  
                {  
                    Debug.Print("Version
history from file:");  
                    PrintVersionHistory(vVersionHistory);  
                }  
            }  

            vVersionHistory = (object[])swDocument.**VersionHistory**();  

            if
(((vVersionHistory != null)))  
            {  
                Debug.Print("Version
history from document:");  
                PrintVersionHistory(vVersionHistory);  
            }  

            Debug.Print("view-only      =
" + swDocument.**IsOpenedViewOnly**());  
            Debug.Print("read-only      =
" + swDocument.**IsOpenedReadOnly**());  
            Debug.Print("blocking
state = " + BlockingState2String((swBlockingStates\_e)swDocument.**GetBlockingState**()));  

        }  

        private
void
PrintVersionHistory(object[]
vVersionHistory)  
        {  
            object[]
vSplitResults = null;  
            string
strFormatVersion = null;  
            string
strDateCodes = null;  
            string
vDateCode = null;  
            string
vHistoryEntry = null;  

            foreach
(string
vHistoryEntry\_loopVariable in
vVersionHistory)  
            {  
                vHistoryEntry = vHistoryEntry\_loopVariable;  

                Debug.Print("  "
+ vHistoryEntry);  
                vSplitResults = vHistoryEntry.Split('[');  
                strFormatVersion = (string)vSplitResults[0];  
                strDateCodes = vSplitResults[1].ToString().Replace(']',
' ');  
                vSplitResults = strDateCodes.Split(',');  
                Debug.Print("    format
version = " + strFormatVersion);  

                foreach
(string
vDateCode\_loopVariable in
vSplitResults)  
                {  
                    vDateCode = vDateCode\_loopVariable;  
                    Debug.Print("      
datecode = " + vDateCode);  
                }  

            }  

        }  

        private
string
BlockingState2String(swBlockingStates\_e
nBlockingState)  
        {  
            string
functionReturnValue = null;  

            switch
((nBlockingState))  
            {  
                case
swBlockingStates\_e.swEditorBlock:  
                    functionReturnValue = 
"editor block";  

                    break;  

                case
swBlockingStates\_e.swEditSketchBlock:  
                    functionReturnValue = 
"edit sketch block";  

                    break;  

                case
swBlockingStates\_e.swFullBlock:  
                    functionReturnValue = 
"full block";  

                    break;  

                case
swBlockingStates\_e.swModifyBlock:  
                    functionReturnValue = 
"modify block";  

                    break;  

                case
swBlockingStates\_e.swNoBlock:  
                    functionReturnValue = 
"no block";  

                    break;  

                case
swBlockingStates\_e.swPartialModifyBlock:  
                    functionReturnValue = 
"partial modify block";  

                    break;  

                case
swBlockingStates\_e.swSystemBlock:  
                    functionReturnValue = 
"system block";  

                    break;  

                case
swBlockingStates\_e.swViewOnlyBlock:  
                    functionReturnValue = 
"view only block";  

                    break;  

                default:  
                    functionReturnValue = 
"<unknown blocking state>";  

                    break;  

            }  
            return
functionReturnValue;  

        }  

        public
SldWorks
swApp;  

    }  
}