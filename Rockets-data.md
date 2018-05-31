**Endpoint:** https://api.spacexdata.com/v2/rockets

**API wiki:** https://github.com/r-spacex/SpaceX-API/wiki/Rocket-Info

**Example usage:**
```csharp
List<RocketInfo> allRockets = oddity.Rockets.GetAll().Execute();
RocketInfo rocket = oddity.Rockets.GetAbout().WithType(RocketId.FalconHeavy).Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| Id                  | RocketId.Falcon1 | RocketId? |
| Name                | Falcon 1| string |
| Active              | false | bool?|
| Stages        | 2      | uint? |
| Boosters       | 0      | uint? |
| CostPerLaunch  | 6700000    | uint? |
| SuccessRatePct | 40      | uint? |
| FirstFlight | 2006-03-24      | DateTime? |
| Country     | Republic of the Marshall Islands      | string |
| Company     | SpaceX   | string |
| Height.Meters     | 22.25      | float? |
| Height.Feet     | 73      | float? |
| Diameter.Meters     | 1.68      | float? |
| Diameter.Feet     | 5.5      | float? |
| Mass.Kilograms | 30146      | float? |
| Mass.Pounds | 66460      | string |
| PayloadWeights.Id | PayloadType.LEO      | PayloadType? |
| PayloadWeights.Name     | Low Earth Orbit      | string |
| PayloadWeights.Kilograms | 450      | float? |
| PayloadWeights.Pounds | 992      | float? |
| FirstStage.Reusable     | false      | bool? |
| FirstStage.Engines | 1      | uint? |
| FirstStage.FuelAmountTons| 44.3      | float? |
| FirstStage.BurnTimeSeconds | 169      | uint? |
| FirstStage.ThrustSeaLevel.Kilonewtons | 420      | float? |
| FirstStage.ThrustSeaLevel.PoundsForce | 94000      | float? |
| FirstStage.ThrustVacuum.Kilonewtons | 480      | float? |
| FirstStage.ThrustVacuum.PoundsForce | 110000      | float? |
| SecondStage.Engines     | https://en.wikipedia.org/wiki/Pad_abort_test      | string |
| SecondStage.FuelAmountTons | https://en.wikipedia.org/wiki/Pad_abort_test      | string |
| SecondStage.BurnTimeSeconds | https://en.wikipedia.org/wiki/Pad_abort_test      | string |
| SecondStage.Thrust.KiloNewtons | https://en.wikipedia.org/wiki/Pad_abort_test      | string |
| SecondStage.Thrust.PoundsForce | https://en.wikipedia.org/wiki/Pad_abort_test      | string |
| SecondStage.Payloads.CompositeFairing.Height.Meters     | 3.5      | float? |
| SecondStage.Payloads.CompositeFairing.Height.Feet     | 11.5      | float?|
| SecondStage.Payloads.CompositeFairing.Diameter.Meters     | 1.5      | float?|
| SecondStage.Payloads.CompositeFairing.Feet     | 4.9      | float? |
| Engines.Number     | 1      | uint? |
| Engines.Type     | EngineType.Merlin      | EngineType? |
| Engines.Version     | 1C      | string |
| Engines.Layout     | single      | string |
| Engines.EngineLossMax | 0      | uint?|
| Engines.FirstPropellant | liquid oxygen      | string |
| Engines.SecondPropellant | RP-1 kerosene      | string |
| Engines.ThrustSeaLevel.KiloNewtons     | 420      | float?|
| Engines.ThrustSeaLevel.PoundsForce | 94000      | float?|
| Engines.ThrustVacuum.KiloNewtons     | 480      | float?|
| Engines.ThrustVacuum.PoundsForce | 110000      | float?|
| Engines.ThrustToWeight | 96      | uint? |
| LandingLegs.Number | 4      | uint? |
| LandingLegs.Material | carbon fiber      | string |
| Description | Falcon 9 is a two-stage rocket designed and manufactured by SpaceX for the reliable and safe transport of satellites and the Dragon spacecraft into orbit.      | string |