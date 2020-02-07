# Object hierarchy structure

## Geometry

### 2D - Planar
**Point2D** - a point is a primitive notion upon which the geometry is built, described in 2D [Wiki](https://en.wikipedia.org/wiki/Point_(geometry))  
**Line2D** - a line is straight, has no thickness, extends in both directions without end (infinity) [Wiki](https://en.wikipedia.org/wiki/Line_coordinatest)  
**Vector2D** -  described in 2D [Wiki](https://en.wikipedia.org/wiki/Euclidean_vector). 

**Segment2D** - a line segment is a part of a line that is bounded by two distinct endpoints [Wiki](https://en.wikipedia.org/wiki/Line_segment)  
**Polygon2D** - a polygon is a plane figure that is described by a finite number of straight-line segments connected to form a closed polygonal chain or polygonal circuit described in 2D define by points, can query Segment2D [Wiki](https://en.wikipedia.org/wiki/Polygon)   
   
**Rectangle2D** - described in 2D, like BoundingBox2D but it does not need to be parallel to X,Y-axis
**Triangle2D** -  described in 2D.  
**Circle2D** -  described in 2D.  
**Arc2D** -  described in 2D [Wiki](https://en.wikipedia.org/wiki/Arc_(geometry)).  

**BoundingBox2D** -  described in 2D, it is always parallel to X,Y-axis. Could be query any geometry apart from Point2D [Wiki](https://en.wikipedia.org/wiki/Minimum_bounding_box)    
**ICurve2D** -  described in 2D.   
**IGeometry2D** -  any object above in 2D.   

### 3D - Spatial
**Point3D** - a point is a primitive notion upon which the geometry is built, described in 3D [Wiki](https://en.wikipedia.org/wiki/Point_(geometry))  
**Polygon3D** - a polygon is a plane figure that is described by a finite number of straight line segments connected to form a closed polygonal chain or polygonal circuit described in 3D.[Wiki](https://en.wikipedia.org/wiki/Polygon) like polyline but always planar and closed     
**Polyline3D** - a polyline can be open and not plana
**PolyCurve3D** - a polyline, maybe made from curves   
**PolyCurveLoop3D** - a polyline, maybe made from curves, always closed
**ICurve3D** -  described in 3D.   
**Surface** -  any bounded closed shape in 3D.   
**Face** -  planar representation so flap on plane described in 3D but may contain curvy edges.   
**SAMGeometry3D** -  anyobject above in 3D.   
**SAMGeometry** -  any object above in 2D or 3D.   


## Analytical

**PlanarEdge** - a 2D edge is a particular type of Curve2D. Belong to PlanarBoudry  [Wiki](https://en.wikipedia.org/wiki/Edge_(geometry))   
**Edge** - an 3D edge is a particular type Curve3D. Belong to Opening  [Wiki] (https://en.wikipedia.org/wiki/Edge_(geometry))  
**PlanarBoudry** - list of PlanarEdges   
**Opening** - Window, Door, Rooflight belong to Panel made by Edges, could be converted to PlanarBoudry   
**Panel** - Wall, Floor, Roof that might have Openings or Shade made by Edges, could be converted to PlanarBoudry, could be converted to Face for geometry only      
**Space** - Manifold/ watertight Space belong to Building, made by Panels  [Wiki](https://en.wikipedia.org/wiki/Topological_space)  
**Levels** - list of Levels contrains elevation       
**Building** - cluster of one or more spaces and panels, contains Levels    