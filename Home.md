<img src="https://user-images.githubusercontent.com/26113670/109422479-9e8c7e80-79d3-11eb-8a88-9cf7f2ca0b1e.png" width="800">

Welcome to the SAM wiki!

It is currently tested on Rhino 6 (6.32.20340.21001), Rhino 7 and Revit 2020 and 2021

SAM is a workflow that allows you to run and generate simulation models in Revit and Rhino -> it generates SAM Analytical Models in GH and is able to send them to gbXML, gem, Honeybee and Tas. Additionally, all of the results and assumptions are stored in the model and can be sent to Revit. So, by having a Rhino model, you can now generate it to a Revit model with the geometry and data.

SAM also uses SI units apart from temperature, which is in degrees Celsius.

***


Down below the generic approach and [structure](https://user-images.githubusercontent.com/26113670/90009012-32dfff80-dc95-11ea-9eab-c442548d13d4.png) can be seen.

![Structure](https://user-images.githubusercontent.com/26113670/90009012-32dfff80-dc95-11ea-9eab-c442548d13d4.png)

Analytical Model -> Adjacency Cluster -> Spaces,Panels -> Geometry3D, 2D

Use the `Inspect` component to query any object


***


Colours:
![Edges](https://user-images.githubusercontent.com/26113670/90009714-7dae4700-dc96-11ea-80e5-d2e82519f212.png)

PanelType:  
![PanelType Colors](https://user-images.githubusercontent.com/14005893/31637567-2ab03456-b2c7-11e7-8293-29285f8341ea.png)


***
In Construction Material we can build in layers from the inside to the outside. 
![Material Rule](https://user-images.githubusercontent.com/26113670/92572622-96e9e980-f27c-11ea-9846-bc66a4d62c32.png)

So, we can build the internal floors from the ceiling void side.

***
Panel Tilt 
Roof = 0deg, Wall = 90deg, Floor = 180deg

***
Panel  Azimuth
North= 0deg, East = 90deg, South= 180deg, West= 270deg

