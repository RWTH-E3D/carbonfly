# OpenFOAM v13 Adaptation

This example is based on [Carbonfly](https://github.com/RWTH-E3D/carbonfly)'s original [Example 5: Dynamic Breathing](https://github.com/RWTH-E3D/carbonfly/tree/master/examples#example-05). It has been adapted from [OpenFOAM v10](https://doc.cfd.direct/openfoam/user-guide-v10/) to [OpenFOAM v13](https://doc.cfd.direct/openfoam/user-guide-v13/), with the solver changed to `multicomponentFluid`. The simulation can be run using the unified `foamRun` command, which was introduced in OpenFOAM v11.

This example directly reuses the same mesh generated in v10.
The `snappyHexMeshDict` has been updated to support v13. You may regenerate the mesh using `snappyHexMesh` if needed, though the final mesh may differ slightly.

To accommodate the solver change, the discretization scheme and some relaxation factors have been fine-tuned to improve convergence stability. All other physical models, such as radiation, remain unchanged.

Adaptation and testing were completed using Windows 10 with WSL2 (Ubuntu 26.04) and OpenFOAM v13. Please refer to OpenFOAM's [installation guide](https://openfoam.org/download/13-ubuntu/).

## How to Use

1. Open an Ubuntu 26.04 terminal window on Windows where OpenFOAM v13 is already installed. 

2. Use the `cd` command to navigate to the directory for this example (for example, `cd /mnt/c/Data/butterfly-next/examples/openfoam/carbonfly/05_dynamic_respiration_v13`), and 

3. then use the `foamRun` command to start the simulation.

4. Residuals can also be monitored using `foamMonitor` in a **new** Ubuntu terminal window (for example, `foamMonitor -l postProcessing/residuals/0/residuals.dat`).


### Residuals

![Residuals](./residuals.png)
