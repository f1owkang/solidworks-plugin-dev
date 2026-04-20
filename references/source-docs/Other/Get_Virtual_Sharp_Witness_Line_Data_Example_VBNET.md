# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Get Virtual Sharp Witness Line Data Example (VB.NET)

This example shows how to get the geometry data of all of the virtual sharp
witness lines in a drawing.

'----------------------------------------------------------------------------  
' Preconditions: Open the drawing of a part that contains one or more  
' virtual sharps with witness lines.  
'  
' Postconditions: Inspect the Immediate Window for virtual sharp witness
line  
' geometry data.  
'
---------------------------------------------------------------------------  
Imports
SolidWorks.Interop.sldworks  
Imports
SolidWorks.Interop.swconst  
Imports
System.Runtime.InteropServices  
Imports
System  
Imports
System.Diagnostics  

Partial
Class
SolidWorksMacro  

    Dim
swModel As
ModelDoc2  
    Dim
pDrawing As
DrawingDoc  
    Dim
swView As
View  
    Dim
Count As
Long  
    Dim
size As
Long  
    Dim
entitiesData As
Object  
    Dim
index As
Long  
    Dim
entityCounts As
Long  
    Dim
entType As
Long  
    Dim
linesCount As
Long  
    Dim
arcsCount As
Long  
    Dim
VirtualSharpNum As
Long  
    Dim
j As 
Long  

    Sub
main()  

        swModel = swApp.ActiveDoc  
        pDrawing = swModel  

        swView = pDrawing.GetFirstView  
        While
Not swView
Is 
Nothing  

            Debug.Print("Drawing
view: " & swView.Name)  

            Count = swView.**GetWitnessEntitiesCount**(size)  

            Debug.Print("  Number of
virtual sharp witness lines: " & Count)  
            Debug.Print("  Size of
virtual sharp witness line geometry data array: "
& size)  

            If
(Count > 0) Then  
                entitiesData = swView.**GetWitnessGeomInfo**  

                If
Not
IsNothing(entitiesData) Then  
                    VirtualSharpNum = 0  
                    index = 0  
                    entityCounts = 0  
                    While
entityCounts < Count - 1  
                        Debug.Print("    Virtual
sharp " & VirtualSharpNum)  
                        Debug.Print("      Color:
" & entitiesData(index))  
                        index = index + 1  
                        Debug.Print("      Line
style (swLineStyles\_e): " &
entitiesData(index))  
                        index = index + 1  
                        Debug.Print("      Line
weight: (swLineWeights\_e): " &
entitiesData(index))  
                        index = index + 1  
                        Debug.Print("      Layer
ID: " & entitiesData(index))  
                        index = index + 1  
                        Debug.Print("      Layer
override (swLayerOverride\_e):" &
entitiesData(index))  
                        index = index + 1  

                        entType = entitiesData(index)  
                        Debug.Print("      Entity
type: " & entType)  
                        If
(entType = 0) Then  
                            index = index +
1  
                            linesCount = entitiesData(index)  
                            Debug.Print("      Line
count: " & linesCount)  
                            index = index + 1  

                            For
j = 0 To
linesCount - 1  
                                Debug.Print("        Start:
x =" & entitiesData(index) & 
" y =" &
entitiesData(index + 1) & " z ="
& entitiesData(index + 2))  
                                index = index + 3  
                                Debug.Print("        End:  
x =" & entitiesData(index) & 
" y =" &
entitiesData(index + 1) & " z ="
& entitiesData(index + 2))  
                                index = index + 3  
                            Next
j  
                            entityCounts = entityCounts + linesCount  
                        End
If  

                        entType =
entitiesData(index)  
                        Debug.Print("      Entity
type: " & entType)  
                        If
(entType = 1) Then  
                            index = index +
1  
                            arcsCount = entitiesData(index)  
                            Debug.Print("      Arc
count: " & arcsCount)  
                            index = index + 1  

                            For
j = 0 To
arcsCount - 1  
                                Debug.Print("        Start:  x
=" & entitiesData(index) & 
" y =" &
entitiesData(index + 1) & " z ="
& entitiesData(index + 2))  
                                index = index + 3  
                                Debug.Print("        End:    x
=" & entitiesData(index) & 
" y =" &
entitiesData(index + 1) & " z ="
& entitiesData(index + 2))  
                                index = index + 3  
                                Debug.Print("        Center:
x =" & entitiesData(index) & 
" y =" &
entitiesData(index + 1) & " z ="
& entitiesData(index + 2))  
                                index = index + 3  
                                Debug.Print("        Normal:
x =" & entitiesData(index) & 
" y =" &
entitiesData(index + 1) & " z ="
& entitiesData(index + 2))  
                                index = index + 3  
                            Next
j  

                            entityCounts = entityCounts + arcsCount  

                        End
If  

                        VirtualSharpNum =
VirtualSharpNum + 1  

                    End
While  

                End
If  
            End
If  

            swView = swView.GetNextView  

        End
While  

    End
Sub  

    Public
swApp As
SldWorks  

End 
Class