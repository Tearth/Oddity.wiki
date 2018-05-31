**Endpoint:** https://api.spacexdata.com/v2/capsules

**API wiki:** https://github.com/r-spacex/SpaceX-API/wiki/Capsule-Info

**Example usage:**
```csharp
List<CapsuleInfo> allCapsules = oddity.Capsules.GetAll().Execute();
CapsuleInfo capsule = oddity.Capsules.GetAbout().WithType(CapsuleId.Dragon2).Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| Id                  | CapsuleId.Dragon1| CapsuleId? |
| Name                | Dragon 1| string |
| Active              | true | bool?|
| CrewCapacity | 0      | uint? |
| SidewallAngleDegrees | 15      | uint? |
| OrbitDurationYears | 2| uint? |
| Heatshield.Material | PICA-X | string |
| Heatshield.SizeMeters | 3.6      | float? |
| Heatshield.TempDegrees| 3000      | uint?|
| Heatshield.DevPartner | NASA | string |
| Thrusters.Type | ThrusterType.Draco      | ThrusterType? |
| Thrusters.Amount| 18| uint? |
| Thrusters.Pods| 4      | uint? |
| Thrusters.FirstPropellant     | nitrogen tetroxide      | string |
| Thrusters.SecondPropellant | monomethylhydrazine| string |
| Thrusters.Thrust.KiloNewtons | 0.4| float?|
| Thrusters.Thrust.PoundsForce | 90      | float? |
| LaunchPayloadMass.Kilograms     | 6000      | float?|
| LaunchPayloadMass.Pounds | 13228 | float?|
| LaunchPayloadVolume.CubicMeters | 25 | float?|
| LaunchPayloadVolume.CubicFeet | 883 | float?|
| ReturnPayloadMass.Kilograms     | 3000| float?|
| ReturnPayloadMass.Pounds | 6614| float?|
| ReturnPayloadVolume.CubicMeters | 11| float?|
| ReturnPayloadVolume.CubicFeet | 388 | float?|
| PayloadWeights.Pounds | 992      | float? |
| PressurizedCapsuleVolume.CubicMeters| 11| float? |
| PressurizedCapsuleVolume.CubicFeet| 388| float? |
| Trunk.TrunkVolume.CubicMeters | 14      | float? |
| Trunk.TrunkVolume.CubicFeet| 494 | float? |
| Trunk.Cargo.SolarArray | 2| uint? |
| Trunk.Cargo.UnpressurizedCargo| true | bool? |
| HeightWithTrunk.Meters | 7.2 | float? |
| HeightWithTrunk.Feet | 23.6 | float? |
| Diameter.Meters | 3.7 | float? |
| Diameter.Feet | 12 | float? |