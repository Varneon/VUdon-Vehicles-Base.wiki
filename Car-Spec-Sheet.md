Car Spec Sheet is a ScriptableObject for describing the properties of a car and can be used as a data source for creating a new car preset for a VRChat world.

> ### :information_source: VUdon Vehicles framework uses metric system

## Properties

| Name | Description |
| - | - |
| Name | Name of the car |
| Description | Description of the car |
| Make | Make of the car |
| Model | Model of the car |
| Year | Production year of the car |
| Weight | Default operational weight of the car |
| Top speed | Top speed of the car in km/h |
| Idle RPM | Idle RPM of the engine |
| Max RPM | Max RPM of the engine |
| Max Engine Torque | Maximum torque of the engine in Nm |
| Engine Torque Curve | Normalized torque curve of the engine _(T0 = 0 RPM, T1 = Max RPM)_ |
| Gear Count | Number of forward gears |
| Gear <X> Ratio | Ratio of each forward gear |
| Reverse Gear Ratio | Ratio of the reverse gear |
| Final Drive Ratio | Ratio of the final drive |