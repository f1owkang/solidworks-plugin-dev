# SOLIDWORKS API Help

# SOLIDWORKS API Help

# Does Part Contain a Weldment Feature Example (VBA)

This example shows how to query a part document to find out if it contains
a weldment feature.

'------------------------------------------------------------

'

' Preconditions: A model document containing a part is
open.

'

' Postconditions: None

'

'------------------------------------------------------------

Option Explicit

Dim swApp As SldWorks.SldWorks

Dim swPartDoc As SldWorks.PartDoc

Dim retVal As Boolean

Sub main()

Set swApp = Application.SldWorks

Set swPartDoc = swApp.ActiveDoc

retVal = swPartDoc.IsWeldment

Debug.Print "Does this part contain a weldment feature?
" & retVal

End Sub