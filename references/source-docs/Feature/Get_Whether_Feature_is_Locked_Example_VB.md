# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Get Whether Feature is Frozen Example (VBA)

This example shows how to get whether a feature is frozen.

'---------------------------------------------------------------------------  
' Preconditions:  
' 1. Open a part or assembly.  
' 2. Select a frozen feature in the FeatureManager design tree.  
'  
' Postconditions: Inspect the Immediate Window.  
'------------------------------------------------

Option Explicit

Sub main()

    Dim swApp                  
As SldWorks.SldWorks  
    Dim swModel                
As SldWorks.ModelDoc2  
    Dim swSelMgr               
As SldWorks.SelectionMgr  
    Dim swFeat                 
As SldWorks.Feature  
    Dim bRet                   
As Boolean

    Set swApp = Application.SldWorks  
    Set swModel = swApp.ActiveDoc  
    Set swSelMgr = swModel.SelectionManager  
    Set swFeat = swSelMgr.GetSelectedObject6(1, -1)

    bRet = swFeat.**IsFrozen**  
    Debug.Print "Feature is frozen? " & bRet

End Sub