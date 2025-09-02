# Anatomy-Approximation-Analysis

The MATLAB class Approxi provides a framework for approximating anatomical volume models using clumped-sphere models with iterative scaling to adapt to target volumes and model comparison. Developed for applications in orthopaedics, biomechanics, and computational geometry.

---

## Key Features

### Sphere Model Generation
1. **Multi-Sphere Model Generation:** Interface with Sihaeri's clumped sphere algorithm  
2. **Volume Scaling**  
   - Voxel-based intersection of sphere models and reference geometries.  
   - Iterative scaling of sphere models to match target volumes.  
3. **Model Comparison:** Frequency analysis of voxel occupancy across different models (multiple scoring metrics)  
4. **Geometric Analysis:** Vertex-to-nearest-neighbour distance mapping between original surface models and sphere models (with color-coded results).  

---

## How to Use
1. **Code structure:** The Approxi Class can be integrated into a corresponding main script. The key parts of the code are extracted into individual functions for reuse.  
2. **Import:** Import your STL (or mesh) into MATLAB and make sure required functions like *DEM-clumpedSphere (populateSpheres)* and *inpolyhedron* are added to your MATLAB path  
3. **Generate Multi-sphere Models:** Create multi-sphere models from input meshes using the DEM-clumpedSphere method  
4. **Run Volume Intersection:** Compute voxel-based intersections between multi-sphere models and a reference geometry and adjust multi-sphere models to match target volumes  
5. **Compare and visualize Models:** Compare the voxel frequency across multiple multi-sphere models and calculate the distances between the multi-sphere models and the original surface model for 2D/3D visualisation  

---

## Use Cases
- Orthopaedic and biomechanical volume modelling  
- Shape approximation of complex structures with multi-sphere models  
- Model selection based on voxel-based fit metrics  
- Distance-based analysis between patient-specific geometries and approximations  

---

## Benefits
- **Multi-Sphere Model** for complex geometries  
- **Scalable models (voxel-based):** Automatically adjusted to target volumes  
- **Visualization-ready outputs:** Distance maps  

---

## Keywords
`sphere approximation`, `clumped spheres`, `volume intersection`, `voxel grid`, `biomechanics`, `orthopaedics`, `mesh analysis`, `distance mapping`

---

## Compatibility
These class is compatible with MATLAB and can be easily integrated into existing workflows to generate multi-sphere models from anatomical models.  
It is optimised for **MATLAB 2024a** but should be compatible with the most recent versions of MATLAB.

---

## Disclaimer
This MATLAB class is provided on the MATLAB File Exchange for educational and research purposes.  
Users should ensure that the class meets their specific analysis requirements and may need to adapt it accordingly.  
The code is provided *"as-is,"* and the author assumes no responsibility for its use or any consequences thereof.

---

## Cite As
Carina Micheler (2025). [Anatomy Approximation Analysis](https://www.mathworks.com/matlabcentral/fileexchange/181340-anatomy-approximation-analysis), MATLAB Central File Exchange. Abgerufen 2. September 2025.
