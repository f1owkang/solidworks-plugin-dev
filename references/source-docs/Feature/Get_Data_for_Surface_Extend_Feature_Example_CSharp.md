# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Get Data for Surface-extend Feature Example (C#)

This example shows how to get the data for the selected surface-extend
feature.

//----------------------------------------------------------------------------  
// Preconditions:  
// 1. Open a model document with a surface-extend feature.  
// 2. Select the surface-extend feature.  
//  
// Postconditions: Inspect the Immediate window.  
//---------------------------------------------------------------------------  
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
SurfaceExtendFeatureData\_CSharp.csproj  
{  
    partial
class
SolidWorksMacro  
    {  

        public
void Main()  
        {  
            ModelDoc2
swModel = default(ModelDoc2);  
            SelectionMgr
swSelMgr = default(SelectionMgr);  
            Feature
swFeat = default(Feature);  
            SurfaceExtendFeatureData
swSurfExtend = default(SurfaceExtendFeatureData);  

            swModel = (ModelDoc2)swApp.**ActiveDoc**;  
            swSelMgr = (SelectionMgr)swModel.**SelectionManager**;  
            swFeat = (Feature)swSelMgr.**GetSelectedObject6**(1,
-1);  
            swSurfExtend = (SurfaceExtendFeatureData)swFeat.**GetDefinition**();  

            Debug.Print("File
= " + swModel.**GetPathName**());  
            Debug.Print("Feature
= " + swFeat.**Name**);  
            Debug.Print("  
Extended distance =  " + swSurfExtend.**Distance**);  
            Debug.Print("  
Type of surface-extend feature =  " + swSurfExtend.**Type**);  

        }  

        public
SldWorks
swApp;  

    }  
}