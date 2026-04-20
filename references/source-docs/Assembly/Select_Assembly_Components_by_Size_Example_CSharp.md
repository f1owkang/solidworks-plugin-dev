# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Select Assembly Components by Size Example (C#)

This example shows how to select components by percent of assembly size.

//----------------------------------------------------------------------------  
// Preconditions: Open an assembly.  
//  
// Postconditions: Selects components that are 30% of the size of the  
// assembly or smaller.  
//
---------------------------------------------------------------------------  
using
SolidWorks.Interop.sldworks;  
using
SolidWorks.Interop.swconst;  
using
System.Runtime.InteropServices;  
using
System;  
namespace
SelectComponentsBySize\_CSharp.csproj  
{  
    partial
class
SolidWorksMacro  
    {  

        ModelDoc2
Part;  
        AssemblyDoc
assem;  

bool 
result;  

        public
void Main()  
        {  
            Part = (ModelDoc2)swApp.**ActiveDoc**;  
            assem = (AssemblyDoc)Part;  
            result
= assem.**SelectComponentsBySize**(30.0);  

        }  

        public
SldWorks
swApp;  

    }  
}