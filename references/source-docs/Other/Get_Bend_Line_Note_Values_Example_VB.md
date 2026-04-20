# SOLIDWORKS API Help

# SOLIDWORKS API Help

# Get Bend Line Note Values Example (VBA)

This example shows how to get bend line note values.

'------------------------------------------------  
' Preconditions:   
' 1. Open a drawing document containing views of a sheet metal  
'    flat
pattern configuration with bend line notes.  
' 2. Select a bend line note.  
'  
' Postconditions: Prints the bend line note value to the  
' the Immediate window.  
'-------------------------------------------------

Option Explicit

Dim swApp As SldWorks.SldWorks

Dim swModel As SldWorks.ModelDoc2

Dim swSelMgr As SldWorks.SelectionMgr

Dim swNote As SldWorks.Note

Dim startMathPoint As SldWorks.MathPoint

Dim endMathPoint As SldWorks.MathPoint

Dim UpOrDown As Boolean

Dim Angle As Double

Dim Radius As Double

Dim IsBendNote As Boolean

Sub main()

> Set swApp = Application.SldWorks
>
> Set swModel = swApp.ActiveDoc
>
> Set swSelMgr = swModel.SelectionManager
>
> Set swNote = swSelMgr.GetSelectedObject6(1,
> -1)
>
> IsBendNote = swNote.GetBendLineValues(UpOrDown,
> Angle, Radius, startMathPoint, endMathPoint)
>
> Debug.Print "Up (True) or Down (False): " &
> UpOrDown
>
> ' 1 radian = 180/p
> = 57.295779513 or approximately 57.3
>
> Debug.Print "Angle: " & Angle \* 57.3 &
> " degrees"
>
> Debug.Print "Radius: " & Radius \* 1000#;
> 0 & " mm"

End Sub