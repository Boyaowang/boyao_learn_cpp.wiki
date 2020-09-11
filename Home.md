# P1 Model

[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)

[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)](https://travis-ci.org/joemccann/dillinger)

To understand the P1 model in coalChemistryFoam

### In coalChemistryFoam.C

createFields.H is included. In createFields.H, [createRadiationModel.H](https://github.com/OpenFOAM/OpenFOAM-7/blob/master/src/radiationModels/include/createRadiationModel.H) is included. In createRadiationModel.H:
```cpp
autoPtr<radiationModel> radiation(radiationModel::New(thermo.T()));
```
a object called radiation is constructed, which has type of a pointer to class type **radiationModel**. **autoPtr** is similar to a smart pointer in C++.

In [radiationModel](https://github.com/OpenFOAM/OpenFOAM-7/tree/master/src/radiationModels/radiationModels/radiationModel) folder, there is a file called **radiationModelNew.C**. In this file, ``` Foam::autoPtr<Foam::radiationModel> Foam::radiationModel::New(const volScalarField& T)``` is defined.
 
```cpp
 int main() 
 {
     return;
 }

 Foam::autoPtr<Foam::radiationModel> Foam::radiationModel::New
 (
     const volScalarField& T
 )
 {
     IOobject radIO
     (
         "radiationProperties",
         T.time().constant(),
         T.mesh(),
         IOobject::MUST_READ_IF_MODIFIED,
         IOobject::NO_WRITE,
         false
     );
 
     word modelType("none");
     if (radIO.typeHeaderOk<IOdictionary>(false))
     {
         IOdictionary(radIO).lookup("radiationModel") >> modelType;
     }
     else
     {
         Info<< "Radiation model not active: radiationProperties not found"
             << endl;
     }
 
     Info<< "Selecting radiationModel " << modelType << endl;
 
     TConstructorTable::iterator cstrIter =
         TConstructorTablePtr_->find(modelType);
 
     if (cstrIter == TConstructorTablePtr_->end())
     {
         FatalErrorInFunction
             << "Unknown radiationModel type "
             << modelType << nl << nl
             << "Valid radiationModel types are:" << nl
             << TConstructorTablePtr_->sortedToc()
             << exit(FatalError);
     }
 
     return autoPtr<radiationModel>(cstrIter()(T));
 }
```



