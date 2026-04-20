# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Get Ruled-Surface Feature Data Example (C#)

This example shows how to get ruled-surface feature data.

//-----------------------------------------------------------------  
// Preconditions:  
// 1. Open a part document that contains a ruled-surface feature.  
// 2. Select the ruled-surface feature.  
// 3. Open the Immediate window.  
//  
// Postconditions:   
// 1. Gets the type of ruled-surface feature.  
// 2. Examine the Immediate window.  
//-----------------------------------------------------------------  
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
RuledSurfaceFeatDataType\_CSharp.csproj  
{  
    partial
class
SolidWorksMacro  
    {  

        ModelDoc2
swModel;  
        Feature
swFeat;  
        SelectionMgr
swSelMgr;  

        RuledSurfaceFeatureData
swRuledSurfFeat;  

        public
void Main()  
        {  
            swModel = (ModelDoc2)swApp.**ActiveDoc**;  

            swSelMgr = (SelectionMgr)swModel.**SelectionManager**;  
            swFeat = (Feature)swSelMgr.**GetSelectedObject6**(1,
-1);  
            swRuledSurfFeat = (RuledSurfaceFeatureData)swFeat.**GetDefinition**();  

            // Ruled-surface feature type
as defined in swRuledSurfaceType\_e  
            Debug.Print("Ruled-surface
feature type: " + swRuledSurfFeat.**Type**);  

        }  

        public
SldWorks
swApp;  

    }  
}