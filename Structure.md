# Object hierarchy structure

## Geometry

### 2D - Planar
**Point2D** - a point is a primitive notion upon which the geometry is built, described in 2D [Wiki](https://en.wikipedia.org/wiki/Point_(geometry))  
**Polygon2D** - a polygon is a plane figure that is described by a finite number of straight line segments connected to form a closed polygonal chain or polygonal circuit described in 2D.[Wiki](https://en.wikipedia.org/wiki/Polygon)  

### 3D - Spatial
**Point3D** - a point is a primitive notion upon which the geometry is built, described in 3D [Wiki](https://en.wikipedia.org/wiki/Point_(geometry))  
**Polygon3D** - a polygon is a plane figure that is described by a finite number of straight line segments connected to form a closed polygonal chain or polygonal circuit described in 3D.[Wiki](https://en.wikipedia.org/wiki/Polygon)  

## Analytical

**Edge** - an edge is a particular type of line segment joining two vertices in a polygon. Belong to Panel or Opening  [Wiki](https://en.wikipedia.org/wiki/Edge_(geometry))   
**Opening** - Window, Door, Rooflight belong to Panel  
**Panel** - Wall, Floor, Roof that might have Openings or Shade  
**Space** - Manifold/ watertight Space belng to Building  [Wiki](https://en.wikipedia.org/wiki/Topological_space)  
**Building** - cluster of one or more spaces and panels  