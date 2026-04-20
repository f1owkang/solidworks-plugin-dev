# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Fire Notification When Inserting a Table in a Part Document Example (VBA)

This example shows how to fire a notification when a table is inserted in a part document.

```
'---------------------------------------------------------------
' Preconditions:
' 1. Open a part document.
' 2. Copy Main to the main module.
' 3. Click Insert > Class Module and copy Class to that module.
' 4. Run this macro (press F5).
' 5. Click Insert > Tables > Bill of Materials.
' 6. Click OK in the Bill of Materials PropertyManager page and
'    click OK again.
'
' Postconditions:
' 1. Displays a message box informing you that a table
'    will be inserted in the part.
' 2. Click OK to close the message box.
' 3. Click to place the table.
'---------------------------------------------------------------  
'Main
```

Option Explicit

Dim swApp As SldWorks.SldWorks  
Dim swModel As SldWorks.ModelDoc2  
Dim swPart As SldWorks.PartDoc  
Dim errorstatus As Long, warningstatus As Long  
Dim swPartEvents As Class1

Sub main()

> Set swApp = Application.SldWorks  
> Set swModel = swApp.ActiveDoc
>
> 'Set up events  
> Set swPart = swModel  
> Set swPartEvents = New Class1  
> Set swPartEvents.swPart = swApp.**ActiveDoc**

End Sub

[Back to top](#Top)

##### Class

Option Explicit

Public WithEvents swPart As SldWorks.PartDoc

Private Function **swPart\_InsertTableNotify**(ByVal
TableAnnotation As SldWorks.ITableAnnotation, ByVal TableType As Long, ByVal
TemplatePath As String) As Long  
MsgBox "A table will be inserted. Title: " & TableAnnotation.**Title** & ", Type: "
& TableType & ", and Template path: " & TemplatePath  
End Function

```
Back to top
```

```

```