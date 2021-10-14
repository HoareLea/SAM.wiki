<img src="https://user-images.githubusercontent.com/26113670/109422479-9e8c7e80-79d3-11eb-8a88-9cf7f2ca0b1e.png" width="800">

![](https://user-images.githubusercontent.com/26113670/137307973-e4b5c6e0-05e9-430c-8dff-425eab81c41d.png)

# Welcome to the SAM wiki!

SAM is a workflow allows you to run and generate simulation models in Revit and Rhino -> it generates SAM Analytical Models in GH and is able to send them to gbXML, gem, Honeybee and Tas. Additionally, all of the results and assumptions are stored in the model and can be sent to Revit. So, by having a Rhino model, you can now generate it to a Revit model with the geometry and data.

_currently tested on Rhino 6, Rhino 7 and Revit 2020, 2021, 2022_

# Sustainable Analytical Model (SAM) - Roadmap

### SAM 1.0 - geometry - COMPLETED  <br /> <img src="https://user-images.githubusercontent.com/26113670/137283249-304fdf3f-cb1a-428a-9b9d-1beff125935d.png" height="142">
### SAM 2.0 - dynamic simulation - WIP <br /> <img src="https://user-images.githubusercontent.com/26113670/137288903-10686128-0958-4083-8905-6bcd67912246.png" height="142">

### SAM 3.0 - HVAC systems (component based plant modeller) [inspiration1](https://www.trane.com/cps/uploads/userfiles/educationalresources/admapn016en_0905.pdf)
![systems](https://user-images.githubusercontent.com/26113670/137286033-0781e75d-8e2d-44a1-8108-c924cd84ca32.png)
### SAM 4.0 - controls logic 
### SAM 5.0 - Digital Twin

# SAM - flexible workflow

The workflow that SAM enables can significantly improve the design process, as it allows for faster communication between architects and engineers, improves the documentation process, and increases the overall quality of the models.

The SAM workflow also brings MEP and building physics engineers closer together, where the geometry and data underlying their simulations is co-created and maintained in a common environment (single source of truth). This minimises the typical silo-ed approach where the underlying assumptions in the thermal model on which calculations are based are encapsulated within a model file that MEP engineers would not interrogate or modify. Moving the geometry and simulation parametersto the BIM environment makes them visible and much easier for the wider design team to review, modify, and QA. Full calculation documentation, in the form of PDFs, is automatically produced in a format that is suitable for internal and external issues.

SAM accelerate and enhances the design process required to run energy simulation by generating a ready to run analytical model. Currently SAM links with various tools, toolkits and standards including Revit, Rhino, Ladybug Tools, Topologic, gbXML, Excel, IFC, GEM, Tas and BHoM. Currently the main UI environment platform is Grasshoper3D and Rhino. 

The core feature is that SAM analytical Objects can be described by two main categories: Analytical or Geometry(define in SI Units).

For Analytical Objects, the SAM hierarchy is as follow (including the generic components of each object):  
-	Panel (geometry, PanelType, Aperture, Construction) which defines building element such as Wall, Floor, Roof
-	Adjacency Cluster (Panels, Spaces) which defines relations between Panels and Spaces
-	Analytical Model (Panels, Spaces, Location, Materials, Profiles) which holds all elements together with additional properties of the model

For Geometry Objects, SAM objects such as Panel or Aperture are described by Face3D (planar geometry with external and internal edges):
-	Face3D  *currently supported planar, closed and segmentable edges
-	External Edge 3D and Internal Edges 3D
-	Planar closed geometry (example: Polygon3D) usually described by Plane and related 2D geometry
-	2D closed geometry (example Polygon2D)

All the relations between objects are stored in an Adjacency Cluster from where we can inspect (extract) analytical and geometry objects such as: Panels, Spaces, Shells.

Geometrical representation of space in the analytical model is location point. It does not hold 3D boundary representation but such information can be extracted from Adjacency Cluster. Boundary representation of Space is represented by Shell created based on surrounding panels. 

Currently there are various methods to create an Adjacency Cluster which keeps information about Spaces and Panel relations and is rebuilt to satisfy the tolerance requirement, including: 
-	SAMAnalytical.CreateAdjacencyCluster – using 2D section geometry of roofs/floors to create model
-	SAMAnalytical.CreateAdjacencyClusterByBreps – using closed breps from Rhino
-	SAMAnalytical.CreateAdjacencyClusterByShells – using SAM shells and Panels
-	SAMAalytical.CreateAdjacencyClusterByTopology – using Panels and Topology engine


***



SAM also uses SI units apart from temperature, which is in degrees Celsius.

