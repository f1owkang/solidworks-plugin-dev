# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Create Solid Bodies Using Geometry and Topology Methods Example (VB.NET)

This example shows how to create a solid body using SOLIDWORKS geometry and topology methods.

```
'--------------------------------------------------
' Preconditions: Verify that the specified part
' document template exists.
'
' Postconditions:
' 1. Opens a new part document.
' 2. Creates a part containing a single solid
'    body feature that is the union of a box and
'    a cone.
' 3. Examine the graphics area and FeatureManager 
'    design tree.
'--------------------------------------------------
Imports SolidWorks.Interop.sldworks
Imports SolidWorks.Interop.swconst
Imports System.Runtime.InteropServices
Imports System
Imports System.Diagnostics

Partial Class SolidWorksMacro

    Public Sub main()

        Dim swModel As ModelDoc2
        Dim swModeler As Modeler
        Dim swFeat As Feature
        Dim nConeParam(8) As Double
        Dim vConeArr As Object
        Dim swConeBody As Body2
        Dim nBoxParam(8) As Double
        Dim vBoxArr As Object
        Dim swBoxBody As Body2
        Dim vNewBodyArr As Object
        Dim vNewBody As Object
        Dim swNewPart As PartDoc
        Dim swNewBody As Body2
        Dim swFaultEnt As FaultEntity
        Dim nRetVal As Integer
        Dim nCount As Integer

        ' Form cone
        ' Face center
        nConeParam(0) = 0.0#
        nConeParam(1) = 0.1
        nConeParam(2) = 0.0#
        ' Axis
        nConeParam(3) = 0.0#
        nConeParam(4) = 0.0#
        nConeParam(5) = 1.0#
        ' Base radius
        nConeParam(6) = 0.2
        ' Top radius
        nConeParam(7) = 0.1
        ' Height
        nConeParam(8) = 0.3
        vConeArr = nConeParam

        ' Form box
        ' Face center
        nBoxParam(0) = 0.0#
        nBoxParam(1) = 0.1
        nBoxParam(2) = 0.2
        ' Axis
        nBoxParam(3) = 0.0#
        nBoxParam(4) = 0.0#
        nBoxParam(5) = 1.0#
        ' Width
        nBoxParam(6) = 0.3
        ' Length
        nBoxParam(7) = 0.25
        'Height
        nBoxParam(8) = 0.4
        vBoxArr = nBoxParam

        swModeler = swApp.GetModeler
        swConeBody = swModeler.CreateBodyFromCone((vConeArr))
        swBoxBody = swModeler.CreateBodyFromBox((vBoxArr))
        swFaultEnt = swConeBody.Check3
        nCount = swFaultEnt.Count
        If nCount <> 0 Then
            Debug.Print("Faulty cone!")
            Exit Sub
        End If
        swFaultEnt = swBoxBody.Check3
        nCount = swFaultEnt.Count
        If nCount <> 0 Then
            Debug.Print("Faulty box!")
            Exit Sub
        End If
        vNewBodyArr = swConeBody.Operations2(swBodyOperationType_e.SWBODYADD, swBoxBody, nRetVal)

        swNewPart = swApp.NewDocument("C:\ProgramData\SOLIDWORKS\SOLIDWORKS 2014\templates\Part.prtdot", 0, 0, 0)
        For Each vNewBody In vNewBodyArr
            swNewBody = vNewBody
            ' Create solid body feature
            swFeat = swNewPart.CreateFeatureFromBody3(swNewBody, False, swCreateFeatureBodyOpts_e.swCreateFeatureBodyCheck + swCreateFeatureBodyOpts_e.swCreateFeatureBodySimplify)
        Next

        swModel = swNewPart
        swModel.ViewZoomtofit2()

    End Sub

    ''' <summary>
    ''' The SldWorks swApp variable is pre-assigned for you.
    ''' </summary>
    Public swApp As SldWorks

End Class
```