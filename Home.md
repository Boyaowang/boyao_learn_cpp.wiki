# P1 Model

[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)

[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)](https://travis-ci.org/joemccann/dillinger)

To understand the P1 model in coalChemistryFoam

### In coalChemistryFoam.C

![This is a alt text.](https://cpp.openfoam.org/v7/dir_5ac1f29ed674ce5c3728c81755d8eb86_dep.png "This is a sample image.")

createFields.H is included. In createFields.H, [createRadiationModel.H](https://github.com/OpenFOAM/OpenFOAM-7/blob/master/src/radiationModels/include/createRadiationModel.H) is included. In createRadiationModel.H:
```cpp
autoPtr<radiationModel> radiation(radiationModel::New(thermo.T()));
```
a object called radiation is constructed, which has type of a pointer to class type **radiationModel**. **autoPtr** is similar to a smart pointer in C++.

In [radiationModel](https://github.com/OpenFOAM/OpenFOAM-7/tree/master/src/radiationModels/radiationModels/radiationModel) folder, there is a file called **radiationModelNew.C**. In this file, ``` Foam::autoPtr<Foam::radiationModel> Foam::radiationModel::New(const volScalarField& T)``` is defined.

Finally, the constructor of the **radiationModel** will be called in **radiationModel.C**.
```cpp
 Foam::radiationModel::radiationModel(const word& type, const volScalarField& T)
 :
     IOdictionary(createIOobject(T.mesh())),
     mesh_(T.mesh()),
     time_(T.time()),
     T_(T),
     coeffs_(subOrEmptyDict(type + "Coeffs")),
     solverFreq_(1),
     firstIter_(true),
     absorptionEmission_(nullptr),
     scatter_(nullptr),
     soot_(nullptr)
 {
     initialise();
 }
 ```
 There is a ``` initialise()``` function called in the constructor which is also defined in **radiationModel.C**.
 ```cpp
 void Foam::radiationModel::initialise()
 {
     solverFreq_ = max(1, lookupOrDefault<label>("solverFreq", 1));
 
     absorptionEmission_.reset
     (
         radiationModels::absorptionEmissionModel::New(*this, mesh_).ptr()
     );
 
     scatter_.reset(radiationModels::scatterModel::New(*this, mesh_).ptr());
 
     soot_.reset(radiationModels::sootModel::New(*this, mesh_).ptr());
 }
 ```
 


