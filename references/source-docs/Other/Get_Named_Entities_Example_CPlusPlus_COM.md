# SOLIDWORKS API Help

# SOLIDWORKS API Help

# Get Named Entities Example (C++ COM)

This example shows how to get the named entities.

// -------------------------------------------------------------------

// Preconditions:

//          1)
An part is open.

//          2)
At least one named entity exists in the part.

//

 void
APITestFunction()

 {

     HRESULT
                        hr
= S\_OK;

     VARIANT\_BOOL
                   bRet
= VARIANT\_FALSE;

     CComPtr
<ISldWorks>             pSldWorks;

     CComPtr
<IModelDoc>             pModel;

     CComQIPtr
<IPartDoc>            pPart;

     long
                           nEntCount
= -1;

     CComPtr
<IEntity>               pEntity;

     LPENTITY\*
                      ppEntity
= NULL;

     long
                           i
= -1;

     //
Connect to SOLIDWORKS

     pSldWorks
= TheApplication->GetSWApp();

     ASSERT(pSldWorks);

     hr
= pSldWorks->get\_IActiveDoc(&pModel);

     ASSERT(pModel);

     pPart
= pModel;

     ASSERT(pPart);

     hr
= pPart->GetNamedEntitiesCount
(&nEntCount);

     ASSERT(nEntCount
> 0);

     ppEntity
= new LPENTITY[nEntCount];

     ASSERT(ppEntity);

     ZeroMemory(ppEntity,
nEntCount \* sizeof(LPENTITY));

     hr
= pPart->IGetNamedEntities(nEntCount,
ppEntity);

     ASSERT(S\_OK
== hr);

     for
(i = 0; i < nEntCount; i++)

         {

         CComPtr
<IEntity>               pEntity;

         CComBSTR
                       sEntName;

         pEntity.Attach(ppEntity[i]);

         hr
= pPart->IGetEntityName(pEntity,
&sEntName);

         OutputDebugString(sEntName);

         OutputDebugString(\_T("\n"));

         }

     delete
[] ppEntity;

 }
//void APITestFunction()

 //
-------------------------------------------------------------------