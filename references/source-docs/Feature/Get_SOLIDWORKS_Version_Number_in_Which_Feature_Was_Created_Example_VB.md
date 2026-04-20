# SOLIDWORKS API Help

# SOLIDWORKS API Help

# Get SOLIDWORKS Version Number in which Feature Was Created Example (VBA)

This example shows how to get the SOLIDWORKS version number in which
the selected feature was created.

```
'------------------------------------------------------------------
' Preconditions:
' 1. Open a part and select a feature.
' 2. Open the Immediate window.
'
' Postconditions:
' 1. Gets the version of SOLIDWORKS in which the selected
'    feature was created.
' 2. Examine the Immediate window.
'-------------------------------------------------------------------
Option Explicit
```

```
Dim swApp As SldWorks.SldWorks
Dim swModel As SldWorks.ModelDoc2
Dim swSelMgr As SldWorks.SelectionMgr
Dim swFeat As SldWorks.Feature
```

```
Sub main()
```

```
    Set swApp = Application.SldWorks
    Set swModel = swApp.ActiveDoc
    Set swSelMgr = swModel.SelectionManager
    Set swFeat = swSelMgr.GetSelectedObject5(1)
    Debug.Print "Version of SOLIDWORKS in which feature was created = " & swFeat.GetCreatedVersion
```

```
End Sub
```