# Object hierarchy structure

## Geometry

### 2D - Planar
**Point2D** - a point is a primitive notion upon which the geometry is built, described in 2D [Wiki](https://en.wikipedia.org/wiki/Point_(geometry))  
**Polygon2D** - a polygon is a plane figure that is described by a finite number of straight line segments connected to form a closed polygonal chain or polygonal circuit described in 2D define by points.[Wiki](https://en.wikipedia.org/wiki/Polygon)   
**ICurve2D** -  described in 2D.   

### 3D - Spatial
**Point3D** - a point is a primitive notion upon which the geometry is built, described in 3D [Wiki](https://en.wikipedia.org/wiki/Point_(geometry))  
**Polygon3D** - a polygon is a plane figure that is described by a finite number of straight line segments connected to form a closed polygonal chain or polygonal circuit described in 3D.[Wiki](https://en.wikipedia.org/wiki/Polygon)   
**ICurve3D** -  described in 2D.   

## Analytical

**PlanarEdge** - a 2D edge is a particular type of Curve2D. Belong to PlanarBoudry  [Wiki](https://en.wikipedia.org/wiki/Edge_(geometry))   
**Edge** - an 3D edge is a particular type Curve3D. Belong to Opening  [Wiki] (https://en.wikipedia.org/wiki/Edge_(geometry))  
**PlanarBoudry** - list of PlanarEdges   
**Opening** - Window, Door, Rooflight belong to Panel made by Edges, could be converted to PlanarBoudry   
**Panel** - Wall, Floor, Roof that might have Openings or Shade made by Edges, could be converted to PlanarBoudry, could be converted to Face for geometry only      
**Space** - Manifold/ watertight Space belong to Building, made by Panels  [Wiki](https://en.wikipedia.org/wiki/Topological_space)  
**Levels** - list of Levels contrains elevation       
**Building** - cluster of one or more spaces and panels, contains Levels    