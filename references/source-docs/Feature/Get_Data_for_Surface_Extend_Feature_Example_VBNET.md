# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Get Data for Surface-extend Feature Example (VB.NET)

This example shows how to get the data for the selected surface-extend
feature.

'----------------------------------------------------------------------------  
' Preconditions:  
' 1. Open a model document with a surface-extend feature.  
' 2. Select the surface-extend feature.  
'  
' Postconditions: Inspect the Immediate window.  
'---------------------------------------------------------------------------  

Imports
SolidWorks.Interop.sldworks  
Imports
SolidWorks.Interop.swconst  
Imports
System.Runtime.InteropServices  
Imports
System  
Imports
System.Diagnostics  

Partial
Class
SolidWorksMacro  

    Sub
main()  

        Dim
swModel As
ModelDoc2  
        Dim
swSelMgr As
SelectionMgr  
        Dim
swFeat As
Feature  
        Dim
swSurfExtend As
SurfaceExtendFeatureData  

        swModel = swApp.**ActiveDoc**  
        swSelMgr = swModel.**SelectionManager**  
        swFeat = swSelMgr.**GetSelectedObject6**(1, -1)  
        swSurfExtend = swFeat.**GetDefinition**  

        Debug.Print("File = "
& swModel.**GetPathName**)  
        Debug.Print("Feature = "
& swFeat.**Name**)  
        Debug.Print("   Extended distance
=  " & swSurfExtend.**Distance**)  
        Debug.Print("   Type of surface-extend
feature =  " & swSurfExtend.**Type**)  

    End
Sub  

    Public
swApp As
SldWorks  

End 
Class