# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Fire Notification When Inserting a Table in a Part Document Example (VB.NET)

This example shows how to fire a notification when a table is inserted in a part document.

'---------------------------------------------------------------  
' Preconditions:  
' 1. Open a part document.  
' 2. Verify that the **Tools > Options > System Options >**'    **Stop VSTA debugger on
macro exit** check box is not selected.  
' 3. Run this macro (press F5).  
' 4. Click **Insert > Tables > Bill of Materials**.  
' 5. Click **OK** in the Bill of Materials PropertyManager page
and  
'    click **OK** again.  
'  
' Postconditions:  
' 1. Displays a message box informing you
that a table  
'    will be inserted in the part.  
' 2. Click **OK** to close the message box.  
'    NOTE: Check the taskbar for the
message box if you don't   
'    see it.  
' 3. Click to place the table.  
' 4. Stop the debugger.  
'---------------------------------------------------------------  
Imports
SolidWorks.Interop.sldworks  
Imports
SolidWorks.Interop.swconst  
Imports
System  
Imports
System.Diagnostics  
Imports
System.Collections  

Partial
Class
SolidWorksMacro  

    Public
WithEvents
swPartDoc As
PartDoc  

    Public
Sub
Main()  

        Dim
swModel As
ModelDoc2  
        Dim
openAssem As
Hashtable  

        swModel = swApp.**ActiveDoc**  

        ' Set up event  
        swPartDoc = swModel  
        openAssem = New
Hashtable  
        AttachEventHandlers()  

    End
Sub  

    Sub
AttachEventHandlers()  
        AttachSWEvents()  
    End
Sub  

    Sub
AttachSWEvents()  
        AddHandler
swPartDoc.InsertTableNotify, AddressOf
Me.swPartDoc\_InsertTableNotify  
    End
Sub  

    Private
Function
**swPartDoc\_InsertTableNotify**(ByVal
TableAnnotation As
TableAnnotation, ByVal
TableType As
Integer,
ByVal
TemplatePath As
String)
As
Integer  
        MsgBox("A
table will be inserted. Title: " &
TableAnnotation.**Title** & ", Type: "
& TableType & ", and Template path: "
& TemplatePath)  
    End
Function  

    Public
swApp As
SldWorks  

End
Class