# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Insert and Use Plane with Manipulator Example (VB.NET)

This example shows how to insert a plane with a manipulator.

'--------------------------------------------------------------  
' Preconditions:  
' 1. In the IDE:  
'    a. Click **Project > Add Reference > SolidWorks.Interop.swpublished**

'       on the .NET tab.  
'    b. Copy the code in
[SolidWorksMacro.vb](#solidworksmacro)
to your project  
'       and create a class and copy the code in

[Class1.vb](#class1.vb)

'       to that class.  
'    c. Open the Immediate window.  
' 2. Verify that the specified part exists.  
'  
' Postconditions:  
' 1. Opens the part.  
' 2. Displays a plane with manipulator.  
' 3. Gets the distance, angles, height, and width of the plane.  
' 4. Examine the Immediate window.  
' 5. Hold down the left-mouse button and drag the  
'    plane up and down using the manipulator, which calls
the   
'    handler. Gets the handle index at each drag.  
' 6. Click an edge of the plane and hold down the left-mouse button   
'    and rotate the plane, which calls the handler. Gets the handle

'    index at each rotation.  
' 7. Examine the Immediate window.  
'  
' NOTE: Because the part document is used elsewhere, do not  
' save changes.  
'---------------------------------------------------------------  

' 
SolidWorksMacro.vb

Imports
SolidWorks.Interop.sldworks  
Imports
SolidWorks.Interop.swconst  
Imports System  
Imports System.Diagnostics  
Imports
SolidWorks.Interop.swpublished  

Partial 
Class SolidWorksMacro  

    Public 
WithEvents swHdlr 
As Class1  
    Public swManipulator
As Manipulator  
    Public
swPlaneManipulator As
PlaneManipulator  

    Public 
Sub Main()  

        Dim swModelDoc
As ModelDoc2  
        Dim swModelViewMgr
As ModelViewManager  

        Dim fileName 
As 
String  
        Dim
errors As 
Integer  
        Dim
warnings As 
Integer  

        swHdlr = New
Class1  

        fileName = "C:\Users\Public\Documents\SOLIDWORKS\SOLIDWORKS 2018\samples\tutorial\fillets\knob.sldprt"  
        swModelDoc = swApp.**OpenDoc6**(fileName,
swDocumentTypes\_e.swDocPART, swOpenDocOptions\_e.swOpenDocOptions\_Silent, 
"", errors, warnings)  

        ' Create the plane with a manipulator  
        swModelViewMgr = swModelDoc.**ModelViewManager**  
        swManipulator = swModelViewMgr.**CreateManipulator**(swManipulatorType\_e.swPlaneManipulator,
swHdlr)  
        swPlaneManipulator = swManipulator.**GetSpecificManipulator**  

        ' Set the distance of plane  
        swPlaneManipulator.**Distance** = 0.04  
        Debug.Print("Distance = "
& swPlaneManipulator.**Distance**)  

        'Set the angles of plane  
        swPlaneManipulator.**XAngle** = 2 \* PiVal()
/ 180  
        Debug.Print("X = "
& swPlaneManipulator.**XAngle**)  

        swPlaneManipulator.**YAngle** = 10 \* PiVal() / 180  
        Debug.Print("Y = "
& swPlaneManipulator.**YAngle**)  

        ' Set the height and width of plane  
        swPlaneManipulator.**Height** = 0.1  
        Debug.Print("Height = "
& swPlaneManipulator.**Height**)  

        swPlaneManipulator.**Width** = 0.075  
        Debug.Print("Width = "
& swPlaneManipulator.**Width**)  

        ' Set the color of plane manipulator  
        swPlaneManipulator.**Color** = RGB(255, 0,
0)  

        ' Update the plane's properties  
        swPlaneManipulator.**Update**()  

        ' Show the plane with the manipulator  
        swManipulator.**Show**(swModelDoc)  

    End 
Sub  

    Function
PiVal() As 
Double  
        ' Set PI  
        PiVal = 4 \* System.Math.Atan(1)  
    End 
Function  

    ''' 
<summary>  
    ''' The SldWorks swApp
variable is pre-assigned for you.  
    ''' 
</summary>  

    Public
swApp As SldWorks  

End 

Class

[Back to top](#top)

'Class1.vb

Imports
SolidWorks.Interop.sldworks  
Imports
SolidWorks.Interop.swpublished  
Imports System  
Imports System.Diagnostics  
Imports System.Runtime  

<System.Runtime.InteropServices.ComVisibleAttribute(True)>
\_  
Public 
Class Class1  

    Implements
SwManipulatorHandler2  

    Public 
Sub SwManipulatorHandler2\_**OnUpdateDrag**(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Long, 
ByVal newPosMathPt 
As 
Object)  
        'Public Sub
SwManipulatorHandler2\_OnUpdateDrag(ByVal pManipulator As Object, ByVal
handleIndex As Long, ByVal newPosMathPt As Object) Implements
SolidWorks.Interop.swpublished.SwManipulatorHandler.OnUpdateDrag  
        Debug.Print("SwManipulatorHandler2\_OnUpdateDrag")  
        Debug.Print("  HandleIndex      = "
& handleIndex)  
        Dim swRetManip
As PlaneManipulator  
        swRetManip = pManipulator  

        If (handleIndex =
8) Then  
            Dim
retDist As 
Double  
            retDist = swRetManip.**Distance**  
        Else  
            Dim
angleX As 
Double  
            Dim
angleY As 
Double  
            angleX = swRetManip.**XAngle**  
            angleY = swRetManip.**YAngle**  
        End 
If  

    End
Sub  

    Public
Function
SwManipulatorHandler2\_OnDelete(ByVal
pManipulator As 
Object) 
As Boolean  
    End
Function  

    Public
Sub
SwManipulatorHandler2\_OnDirectionFlipped(ByVal
pManipulator As 
Object)  
    End 
Sub  

    Public
Function
SwManipulatorHandler2\_OnDoubleValueChanged(ByVal
pManipulator As 
Object, 
ByVal Id As
Long, 
ByVal Value 
As 
Double) As
Boolean  
    End
Function  

    Public
Sub
SwManipulatorHandler2\_OnEndNoDrag(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Long)  
    End 
Sub  

    Public
Sub
SwManipulatorHandler2\_OnHandleRmbSelected(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Long)  
    End 
Sub  

    Public
Function
SwManipulatorHandler2\_OnHandleLmbSelected(ByVal
pManipulator As 
Object) 
As Boolean  
    End
Function  

    Public
Sub
SwManipulatorHandler2\_OnHandleSelected(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Long)  
    End 
Sub  

    Public
Sub
SwManipulatorHandler2\_OnItemSetFocus(ByVal
pManipulator As 
Object, 
ByVal Id As
Long)  
    End 
Sub  

    Public
Function
SwManipulatorHandler2\_OnLmbSelected(ByVal
pManipulator As 
Object) 
As Boolean  
    End
Function  

    Public
Function
SwManipulatorHandler2\_OnStringValueChanged(ByVal
pManipulator As 
Object, 
ByVal Id As
Long, 
ByVal Value 
As 
String) As
Boolean  
    End
Function  

    Public
Sub
SwManipulatorHandler2\_OnEndDrag(ByVal
pMani As 
Object, 
ByVal index As
Long)  
    End 
Sub  

    Public
Function OnDelete(ByVal
pManipulator As 
Object) 
As Boolean
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnDelete  
    End 
Function  

    Public
Sub OnDirectionFlipped(ByVal
pManipulator As 
Object) 
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnDirectionFlipped  
    End 
Sub  

    Public
Function
OnDoubleValueChanged(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Integer, 
ByRef Value 
As 
Double) As
Boolean 
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnDoubleValueChanged  
    End 
Function  

    Public
Sub OnEndDrag(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Integer) 
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnEndDrag  
    End 
Sub  

    Public
Sub OnEndNoDrag(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Integer) 
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnEndNoDrag  
    End 
Sub  

    Public
Function
OnHandleLmbSelected(ByVal
pManipulator As 
Object) 
As Boolean
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnHandleLmbSelected  
    End 
Function  

    Public
Sub OnHandleRmbSelected(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Integer) 
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnHandleRmbSelected  
    End 
Sub  

    Public
Sub OnHandleSelected(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Integer) 
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnHandleSelected  
    End 
Sub  

    Public
Sub OnItemSetFocus(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Integer) 
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnItemSetFocus  
    End 
Sub  

    Public
Function
OnStringValueChanged(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Integer, 
ByRef Value 
As 
String) As
Boolean 
Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnStringValueChanged  
    End 
Function  

    Public
Sub OnUpdateDrag(ByVal
pManipulator As 
Object, 
ByVal handleIndex As
Integer, 
ByVal newPosMathPt 
As 
Object) Implements
SolidWorks.Interop.swpublished.ISwManipulatorHandler2.OnUpdateDrag  
    End 
Sub  

End 
Class  

[Back to top](#top)