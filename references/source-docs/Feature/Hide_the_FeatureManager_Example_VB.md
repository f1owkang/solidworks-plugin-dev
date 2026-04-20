# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Hide the FeatureManager Design Tree Example (VBA)

This example shows how to hide the FeatureManager design tree.

```
'------------------------------------------------------
' Preconditions: Open a model document.
'
' Postconditions:
' 1. Hides the FeatureManager design tree.
' 2. Examine SOLIDWORKS.
'--------------------------------------  

Option Explicit
```

Sub main()  

    Dim swApp As SldWorks.SldWorks  
    Dim swModel As SldWorks.ModelDoc2  
    Dim swModDocExt As SldWorks.ModelDocExtension  
    Dim bRet As Boolean  

    Set swApp = Application.SldWorks  
    Set swModel = swApp.**ActiveDoc**  
    Set swModDocExt = swModel.**Extension**  
    bRet = swModDocExt.**HideFeatureManager**(True)  

End Sub