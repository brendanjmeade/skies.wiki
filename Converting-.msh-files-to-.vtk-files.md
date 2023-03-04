# Overview
To visualize results in 3D using [pyvista](https://docs.pyvista.org/) and [kale](https://github.com/brendanjmeade/kale) we seemingly require a clean `.vtk` file.  Gmsh creates in addition to "triangle" cells named "line" and "vertex" which can cause trouble by either not reading in correctly or by creating excess cells in pyvista that are not triangles.  The python snippet below will take an input `.msh` file (e.g., `nankai.msh`) and write a new `.msh` file (e.g., `nankai_clean.msh`).  This `_clean.msh` file can then be converted to a `.vtk` file that will read in with the proper number of triangular cells using the meshio command line tool.

# Steps

Adjust file names below and run this snippet in the folder with the target `.msh` file.

```python
import meshio

msh_file_name = "nankai.msh"
meshio_object = meshio.read(msh_file_name)

for i in sorted(range(len(meshio_object.cells)), reverse=True):
    if meshio_object.cells[i].type != "triangle":
        del meshio_object.cells[i]

meshio_object.write("nankai_clean.msh")
```

This will create a version of the `.msh` file that only has `triangle` cells.  This cleaned file can be converted to a `.vtk` file using the command line utility `meshio`:

```
meshio convert nankai_test_clean.msh nankai_test_clean.vtk
```

# Notes
- I'd like to be able to do the `.msh` to `.vtk` conversion entirely with the python meshio API but I have not figured out how to do this.
