# Instructions for Developers

<!-- TOC -->
- [Instructions for Developers](#instructions-for-developers)
  - [Python library](#python-library)
    - [Documentation](#documentation)
    - [Structure](#structure)
  - [Grasshopper toolbox](#grasshopper-toolbox)
    - [Documentation](#documentation-1)
    - [Structure](#structure-1)
  - [FAQ](#faq)
    - [Q1: Does Carbonfly support other OpenFOAM versions, such as v8, for use with urbanMicroclimateFoam?](#q1-does-carbonfly-support-other-openfoam-versions-such-as-v8-for-use-with-urbanmicroclimatefoam)
    - [Q2: Why does Carbonfly use WSL instead of blueCFD-Core?](#q2-why-does-carbonfly-use-wsl-instead-of-bluecfd-core)
    - [Q3: How can I add a new boundary condition in Carbonfly?](#q3-how-can-i-add-a-new-boundary-condition-in-carbonfly)
    - [Q4: I'm using Rhino 8, but after installing Carbonfly, Grasshopper reports an error: "The User Object could not be created as the base type is missing".](#q4-im-using-rhino-8-but-after-installing-carbonfly-grasshopper-reports-an-error-the-user-object-could-not-be-created-as-the-base-type-is-missing)
    - [Q5: How to perform simulations in newer versions of OpenFOAM?](#q5-how-to-perform-simulations-in-newer-versions-of-openfoam)
<!-- TOC -->

Carbonfly consists of two key components: 

1. a Python library that implements the core functionality and provides the necessary interfaces, and 
2. a Grasshopper toolbox that exposes these features through a user-friendly graphical interface.

```
carbonfly (GitHub Repo)/
├─ carbonfly/              # Carbonfly Python library
├─ documentation/          # Carbonfly toolbox documentation
├─ examples/               # Examples
├─ grasshopper/            # Carbonfly Grasshopper toolbox
│  ├─ UserObjects/         # Grasshopper User Objects
│  └─ icons/               # Icons for GH User Objects
├─ pics/                   # Pictures/screenshots for README
│
├─ CHANGELOG.md            # Changelog
├─ HowToInstall.md         # Installation guide
├─ InstructionsForDevelopers.md  # This file
├─ LICENSE                 # License
└─ README.md               # README
```


## Python library

### Documentation

[Python Library Documentation](https://rwth-e3d.github.io/carbonfly/)

### Structure

```
carbonfly/
├─ case.py                # OpenFOAM case manager
├─ blockmesh_writer.py    # Writes system/blockMeshDict
├─ constant_writer.py     # Writes constant/*
├─ control_dict.py        # Writes system/controlDict & functionObjects
├─ field_writer.py        # Writes 0/* fields (U, T, CO2, p_rgh, etc.)
├─ fv_writer.py           # Writes fvSchemes/fvSolution
├─ snappy_writer.py       # Writes snappyHexMeshDict & surfaceFeatures dicts
├─ boundary.py            # Boundary conditions
├─ geo.py                 # Geometry normalization
├─ iaq.py                 # Indoor Air Quality evaluation
├─ mesh.py                # Rhino Brep -> Mesh conversion & STL export helpers
├─ postproc.py            # Post-processing
├─ utils.py               # Helper functions
├─ wsl.py                 # Launches OpenFOAM in WSL
│
├─ templates/             # Shipped OpenFOAM templates
│  ├─ constant/           # e.g., g, thermophysical...
│  ├─ steadystate/        # fvSchemes / fvSolution for steady-state runs
│  ├─ transient/          # fvSchemes / fvSolution for transient runs
│  └─ residuals/          # residuals functionObject
│
└─ pythermalcomfort/      # Thermal comfort models
   └─ models/
      ├─ two_nodes_gagge.py
      └─ two_nodes_gagge_sleep.py

```

[Back to top ↥](#instructions-for-developers)

## Grasshopper toolbox

### Documentation

[Grasshopper Toolbox Documentation](https://github.com/RWTH-E3D/carbonfly/tree/master/documentation)

### Structure

```
grasshopper/UserObjects/Carbonfly
├─ 01:Create
│  ├─ CreateCFCase        # Create Carbonfly Case
│  ├─ CreateCFGeometry    # Create Carbonfly Geometry
│  │
│  └─ Carbonfly Info      # Information about Carbonfly
│
├─ 02:Boundary
│  ├─ Body                # Manikin body
│  ├─ DynamicRespiration  # Manikin dynamic respiration for transient simulation
│  ├─ DynamicWindow       # Pressure-driven dynamic window for transient simulation
│  ├─ InletVelocity       # For a constant inlet with a given velocity
│  ├─ internalFields      # Initial field definitions
│  ├─ Outlet              # Outlet condition
│  ├─ RecircReturn        # Recirculated return from the room. Pair with RecircSupply.
│  ├─ RecircSupply        # Recirculated supply to the room. Pair with RecircReturn.
│  └─ Wall                # Fixed wall (isothermal solid) condition
│
├─ 03:Recipe
│  ├─ controlDict         # OpenFOAM controlDict settings
│  ├─ fvSchemes           # OpenFOAM fvSchemes settings
│  ├─ fvSolution          # OpenFOAM fvSolution settings
│  │
│  └─ residual control    # Preset residual control list
│
├─ 04:Solution
│  ├─ blockMesh           # Run OpenFOAM blockMesh
│  ├─ runFoam             # Run OpenFOAM
│  ├─ snappyHexMesh       # Run OpenFOAM snappyHexMesh
│  ├─ surfaceFeatures     # Run OpenFOAM surfaceFeatures
│  │
│  ├─ checkMesh           # Run OpenFOAM checkMesh
│  └─ foamMonitor         # Run OpenFOAM foamMonitor
│
├─ 05:Util
│  ├─ Air Exchange Rate (Maas)      # Air exchange rate in m3/h using Maas' formula
│  ├─ BSA (Du Bois)       # Calculate Body Surface Area using Du Bois' formula
│  ├─ CO2 generation rate # Get CO2 generation rate (L/s)
│  ├─ Gagge two-node model          # Gagge Two-node model of human temperature regulation
│  ├─ Gagge two-node model (sleep)  # Adaption of the Gagge model for sleep thermal environment
│  ├─ Surface Wind Pressure         # Computes peak and surface wind pressure
│  │
│  ├─ Manikin LOD 0       # Manikin model Level of Detail 0
│  │
│  └─ Carbonfly Met List  # Preset physical activity (met) list
│
└─ 06:Post-processing
   ├─ internalProbes      # Create OpenFOAM system/internalProbes dictionary for post-processing
   ├─ postProcess         # Run OpenFOAM post-processing for internalProbes
   ├─ Read Results        # Read sampled field values from postProcessing/internalProbes//points.xy
   │
   ├─ CO2-based IAQ       # Evaluate Indoor Air Quality (IAQ) from CO2 concentration, based on different standards
   │
   └─ Carbonfly IAQ Standards       # A preset list of CO2-based IAQ standards
```

The scripts for each GH User Object are saved in `carbonfly/grasshopper/XXXXXX.py`.

[Back to top ↥](#instructions-for-developers)

## FAQ

### Q1: Does Carbonfly support other OpenFOAM versions, such as v8, for use with urbanMicroclimateFoam?

Yes and no. 

You can use most Carbonfly components with OpenFOAM v8 to generate a case and run blockMesh, surfaceFeature, 
snappyHexMesh, and checkMesh.

However, the `buoyantReactingFoam` solver that Carbonfly uses for CO2 simulations is not available in 
OpenFOAM v8. To use [urbanMicroclimateFoam](https://github.com/OpenFOAM-BuildingPhysics/urbanMicroclimateFoam) 
with OpenFOAM v8, for example, you need to edit `run_foam_console()` or better add a new one to `wsl.py` for your 
specific usage. Depending on the solver you used, you may also need to adjust the boundary conditions.

If you would like to try OpenFOAM v8, please follow the steps below:

1. Install OpenFOAM v8 by following the official guide: https://openfoam.org/download/8-ubuntu/

2. Use `/opt/openfoam8/etc/bashrc` as the input for `foam_bashrc`, see the example with Carbonfly `blockMesh` below:

![Example Carbonfly with OpenFOAM v8](pics/Carbonfly_with_OpenFOAM_v8_example.png)

[Back to top ↥](#instructions-for-developers)

### Q2: Why does Carbonfly use WSL instead of blueCFD-Core?

Carbonfly uses WSL (Windows Subsystem for Linux) on Windows 10 or 11 as a bridge to learning and working with 
native OpenFOAM. Most advanced applications and research workflows are ultimately more convenient in WSL or 
a pure Linux environment.

In contrast, blueCFD-Core offers only a limited selection of OpenFOAM versions, and it also requires a separate 
installation process. The effort required for the latter is roughly comparable to setting up WSL. 
Therefore, adopting WSL provides a more flexible, future-proof solution for beginners and advanced users alike.

[Back to top ↥](#instructions-for-developers)

### Q3: How can I add a new boundary condition in Carbonfly?

Below are the steps to create a custom boundary condition for your use:

1. Check the classes in `carbonfly/boundary.py` to see if your needed boundary condition is already defined.

2. If so, you can use it directly in Grasshopper. For reference, see the scripts for each GH User Object in `carbonfly/grasshopper/XXXXXX.py`.

3. If not: 

   1. Add a new class in `carbonfly/boundary.py`
   
   2. Update `field_writer.py` for example `_field_block_text()`

[Back to top ↥](#instructions-for-developers)

### Q4: I'm using Rhino 8, but after installing Carbonfly, Grasshopper reports an error: "The User Object could not be created as the base type is missing".

Your Rhino 8 version is likely outdated. Early versions of Grasshopper for Rhino 8 do not support certain cell types used by Carbonfly. To resolve this issue, please update your Rhino 8 to the latest version.

### Q5: How to perform simulations in newer versions of OpenFOAM?

Given that the solver interface has undergone significant changes starting with OpenFOAM v11, our original Example 5 (Dynamic Respiration) was selected as an example and adapted for [OpenFOAM v13](https://doc.cfd.direct/openfoam/user-guide-v13/). See [examples/OpenFOAMv13/05_dynamic_respiration_v13](./examples/OpenFOAMv13/05_dynamic_respiration_v13) for details.

Based on this example, you can manually modify the cases generated by Carbonfly, or modify the source code to integrate the new interface into Carbonfly. We welcome you to submit relevant pull requests.
