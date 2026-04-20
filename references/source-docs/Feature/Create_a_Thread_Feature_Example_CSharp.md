# SOLIDWORKS API 
 Help

# SOLIDWORKS API Help

# Create a Thread Feature Example (C#)

This example shows how to create and edit a thread feature.

//----------------------------------------------------------------------------   
// Preconditions:   
// 1. Open:  
//    *public\_documents***\samples\tutorial\api\holecube.sldprt**  
// 2. Open an Immediate window.  
//   
// Postconditions:   
// 1. Creates **Thread1**.  
// 2. Modifies the thread start angle of **Thread1**.  
// 3. Inspect the Immediate window.  
//  

// NOTE: Because the model is used elsewhere, do not save changes.  

//----------------------------------------------------------------------------  

using SolidWorks.Interop.sldworks;  
using SolidWorks.Interop.swconst;  
using System.Diagnostics;  

namespace ThreadFeature\_CSharp  
{  
    public partial class SolidWorksMacro  
    {  
        public void Main()  
        {  

            ModelDoc2 swModel = default(ModelDoc2);  
            Feature swFeat = default(Feature);  
            FeatureManager FeatMgr = default(FeatureManager);  
            ThreadFeatureData swThreadFeatData = default(ThreadFeatureData);  
            Edge pEdge = default(Edge);  

            bool boolstatus = false;  

            swModel = (ModelDoc2)swApp.**ActiveDoc**;  
            FeatMgr = swModel.**FeatureManager**;  
            swThreadFeatData = (ThreadFeatureData)FeatMgr.**CreateDefinition**((int)swFeatureNameID\_e.swFmSweepThread);  

            swThreadFeatData.**InitializeThreadData**();  
            swThreadFeatData.**ThreadMethod** = 1;  
            swThreadFeatData.**EndCondition** = (int)swThreadEndCondition\_e.swThreadEndCondition\_UpToSelection;  

            boolstatus = swModel.**Extension**.**SelectByRay**(0.011047195612548, -0.0190800402080527, -0.000365739009737354, 0.164466301431523, -0.479983539625146, -0.861723063044243, 0.00160036844432164, 1, false, 1,  
            0);  
            pEdge = (Edge)((SelectionMgr)(swModel.**SelectionManager**)).**GetSelectedObject6**(1, -1);  
            swThreadFeatData.**Edge** = pEdge;  
            swModel.**ClearSelection2**(true);  
            boolstatus = swModel.**Extension**.**SelectByRay**(0.00850469161018452, -0.0212858011305457, -0.0254798703094821, 0.164466301431523, -0.479983539625146, -0.861723063044243, 0.00160036844432164, 1, true, 1,  
            0);  
            pEdge = (Edge)((SelectionMgr)(swModel.**SelectionManager**)).**GetSelectedObject6**(1, -1);  
            swThreadFeatData.**SetEndConditionReference**(pEdge);  
            swModel.**ClearSelection2**(true);  

            swFeat = FeatMgr.**CreateFeature**(swThreadFeatData);  
            Debug.Print("File = " + swModel.**GetPathName**());  
            swThreadFeatData = (ThreadFeatureData)swFeat.**GetDefinition**();  

            swThreadFeatData.**AccessSelections**((ModelDoc)swModel, null);  
            Debug.Print("Offset the starting location of the helix? " + swThreadFeatData.**Offset**);  
            Debug.Print("Reverse direction of offset? " + swThreadFeatData.**ReverseOffset**);  
            Debug.Print("Offset distance: " + swThreadFeatData.**OffsetDistance**);  
            Debug.Print("Thread starting angle: " + swThreadFeatData.**ThreadStartAngle**);  
            Debug.Print("End condition as defined in swThreadEndCondition\_e: " + swThreadFeatData.**EndCondition**);  
            Debug.Print("End condition offset: " + swThreadFeatData.**EndConditionOffset**);  
            Debug.Print("Reverse end condition offset? " + swThreadFeatData.**EndConditionOffsetReverse**);  
            Debug.Print("End condition offset distance: " + swThreadFeatData.**EndConditionOffsetDistance**);  
            Debug.Print("Keep thread length constant? " + swThreadFeatData.**MaintainThreadLength**);  
            Debug.Print("Thread profile type: " + swThreadFeatData.**Type**);  
            Debug.Print("Size: " + swThreadFeatData.**Size**);  
            Debug.Print("Diameter overridden? " + swThreadFeatData.**DiameterOverride**);  
            Debug.Print("Diameter: " + swThreadFeatData.**Diameter**);  
            Debug.Print("Pitch overridden? " + swThreadFeatData.**PitchOverride**);  
            Debug.Print("Pitch: " + swThreadFeatData.**Pitch**);  
            Debug.Print("Thread method as defined in swThreadMethod\_e: " + swThreadFeatData.**ThreadMethod**);  
            Debug.Print("Flip the profile of the helix about an axis? " + swThreadFeatData.**MirrorProfile**);  
            Debug.Print("How to flip the profile of the helix as defined in swThreadMirrorType\_e: " + swThreadFeatData.**MirrorType**);  
            Debug.Print("Helix rotation angle: " + swThreadFeatData.**RotationAngle**);  
            Debug.Print("Thread wind direction (true = clockwise, false = counterclockwise): " + swThreadFeatData.**RightHanded**);  
            Debug.Print("Multiple thread starts? " + swThreadFeatData.**MultipleStart**);  
            if (swThreadFeatData.**MultipleStart** == true)  
            {  
                Debug.Print("  Number of starts? " + swThreadFeatData.**NumberOfStarts**);  
            }  
            Debug.Print("Trim with the end face? " + swThreadFeatData.**TrimEndFace**);  
            Debug.Print("Trim with the start face? " + swThreadFeatData.**TrimStartFace**);  

            swThreadFeatData.**ThreadStartAngle** = 0.04;  
            swFeat.**ModifyDefinition**(swThreadFeatData, swModel, null);  
        }  

        // The SldWorks swApp variable is pre-assigned for you.  
        public SldWorks swApp;  

    }  
}