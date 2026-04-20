# SOLIDWORKS API Help

# SOLIDWORKS API Help

# Get Model Dependencies Example (C++ COM)

This example shows how to get the names of the dependencies for a model.

// -------------------------------------------------------------------

void APITestFunction()

{

    HRESULT
                                hr
= S\_OK;

    VARIANT\_BOOL
                           bRet
= VARIANT\_FALSE;

    long
                                   nRetVal
= -1;

    CComPtr
<ISldWorks>                     pSldWorks;

    CComPtr<IModelDoc2>
                    pModelDoc;

    long
                                   nNumDepend
= -1;

    BSTR\*
                                  psDepends
= NULL;

    long
                                   i
= -1;

    //
Connect to SOLIDWORKS application

    pSldWorks
= TheApplication->GetSWApp();

    ASSERT(pSldWorks);

    hr
= pSldWorks->get\_IActiveDoc2(&pModelDoc);

    ASSERT(pModelDoc);

    hr
= pModelDoc->IGetNumDependencies(VARIANT\_TRUE,
VARIANT\_TRUE, &nNumDepend);

    ASSERT(nNumDepend
> 0);

    psDepends
= new BSTR[nNumDepend];

    ASSERT(psDepends);

    ZeroMemory(psDepends,
nNumDepend \* sizeof(BSTR));

    hr
= pModelDoc->IGetDependencies2(VARIANT\_TRUE,
VARIANT\_TRUE, VARIANT\_FALSE, psDepends);

    ASSERT(psDepends);

    for
(i = 0; i < nNumDepend / 2; i++)

        {

        CComBSTR
                               sDepend1;

        CComBSTR
                               sDepend2;

        CComBSTR
                               sOutputStr;

        sDepend1.Attach(psDepends[2
\* i + 0]);

        sDepend2.Attach(psDepends[2
\* i + 1]);

        sOutputStr
= sDepend1;

        sOutputStr
+= CComBSTR(\_T(" --> "));

        sOutputStr
+= sDepend2;

        sOutputStr
+= CComBSTR(\_T("\n"));

        OutputDebugString(sOutputStr);

       }

    delete
[] psDepends;

    return;

} //void APITestFunction()

// -------------------------------------------------------------------