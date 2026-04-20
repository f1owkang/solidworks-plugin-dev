# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Start, Update, and Stop Progress Indicator Example (VBA)

This example shows how to create, start, update, and stop a progress
indicator on the SOLIDWORKS status bar.

'----------------------------------------------------------------------------

' Preconditions:   
' 1. Create a VBA macro in SOLIDWORKS.  
' 2. Right-click the macro project name in the Project Explorer and click **'    Insert > UserForm**.  
' 3. Modify **UserForm1 (UserForm)** to look like this:  

![](UserProgressIndicator.gif)

' 4. Copy [Forms - UserForm1](#Forms) 
into **UserForm1 (Code)**.   
' 5. Modify *control\_name* ineach *control\_name*\_Click
subroutine to   
'    match your form.  
' 6. Right-click the macro project name and click **Insert > Module**.  
' 7. Copy [Modules](#Module) into the new module.  
' 8. Open the Immediate window.  
'  
' Postconditions:    
' 1. Shows a dialog box.  
' 2. Click **Start**.   
'    \* Displays a progress indicator on the SOLIDWORKS status bar.  
'    \* Increments the progress indicator to 100% completion.  
' 3. Click **Update** repeatedly to increment the progress indicator in steps
of  
'    10.   
' 4. Inspect the Immediate window to see the return code after each update.  
' 5. Type a new title and click **Update Title** to change the progress
indicator  
'    title.  
' 6. Click **Stop** to remove the progress indicator from the SOLIDWORKS status bar.  
' 7. Click **Exit** to close the dialog box.  
'
---------------------------------------------------------------------------

### Forms - UserForm1

Dim swApp As SldWorks.SldWorks  
Dim pb As SldWorks.UserProgressBar  
Dim Position As Long  
Dim lRet As Long  
Dim retVal As Boolean  
Dim boolstatus As Boolean

Public Sub cmdExit\_Click()

    Unload Me

End Sub

Public Sub cmdPBTitle\_Click()

    retVal = pb.**UpdateTitle**(TextBox1.Text)

End Sub

Public Sub cmdStartPB\_Click()

    boolstatus = pb.**Start**(0, 160,
"Status")  
    Do While Not (Position = 160)  
        Position = Position + 10  
        lRet = pb.**UpdateProgress**(Position)  
    Loop

    Position = 0  
End Sub

Public Sub cmdStopPB\_Click()

    pb.**End**

End Sub

Public Sub UserForm\_Initialize()

    Set swApp = Application.SldWorks

    retVal = swApp.**GetUserProgressBar**(pb)

End Sub

Public Sub cmdUpdatePB\_Click()

    Position = Position + 10

    If (Position = 160) Then Position = 0

    lRet = pb.**UpdateProgress**(Position)

    If lRet <> 2 Then

        Debug.Print "
Result " & lRet

    Else

        MsgBox " User
pressed Esc to cancel ", vbInformation, " API"

        pb.**End**

        End

    End If

End Sub

[Back to top](#Top)

### Modules

Dim swApp As SldWorks.SldWorks  
Sub main()  
    UserForm1.Show vbModeless  
End Sub

[Back to top](#Top)