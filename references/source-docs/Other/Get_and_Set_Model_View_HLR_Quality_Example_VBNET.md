# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Get and Set Model View HLR Quality Example (VB.NET)

This example shows how to get and set the hidden-line removal quality of
model edges.

'----------------------------------------------------------------------------  
' Preconditions: Open a part or assembly document.  
'  
' Postconditions:   
' 1. Sets the hidden-line removal quality to  
'    swHlrQuality\_e.swFastHlr for a fast redraw and lower  
'    image quality of model edges.  
' 2. Examine the Immediate window.  
'----------------------------------------------------------------------------  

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
swModView As
ModelView  

        swModel = swApp.**ActiveDoc**  
        swModView = swModel.**ActiveView**  

        ' Set HLR quality to a fast redraw
and lower image quality of model edges  
        swModView.**HlrQuality** =
swHlrQuality\_e.swFastHlr  

        Debug.Print("File = "
& swModel.**GetPathName**)  
        Debug.Print("  Hidden-line
removal quality as defined in swHlrQuality\_e (1 = swHlrQuality\_e.swFastHlr) = "
& swModView.**HlrQuality**)  

    End
Sub  

    Public
swApp As
SldWorks  

End 
Class