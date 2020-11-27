Welcome to SAM Documentation here is some definitions:

## Naming Convention and Definition

### Operation on Parameters  
**Add** - add a parameter to a list/collection, if already exist will not be added  
**Modify** - modify, update the value of a parameter  
**Remove** - remove, delet a parameter  
**Append** - add to the end of a list/collection  

### Grasshopper Nodes explained  
`_Input` - input Required   
`Input_` - input Optional   
`_Input_` - input Default

### Panel  
`Tilt` - angle in degrees, Floor = 180deg, Roof,Ceiling = 0 deg , Wall = 90 deg  

### Profiles
`Category` - the highest level - anything at the moment for IC is  ProfileGroup, but could be also ProfileType   
`ProfileGroup` - Undefined, Gain, Thermostat, Humidistat   
`ProfileType` - lowest level: Undefined, Occupancy, EquipmentSensible, EquipmentLatent, Lighting, Infiltration, Pollutant, Heating, Cooling, Humidification, Dehumidification, Other