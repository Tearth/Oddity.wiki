**Endpoint:** https://api.spacexdata.com/v2/info/roadster

**Doc:** https://github.com/r-spacex/SpaceX-API/blob/master/docs/roadster.md

**Example usage:**
```csharp
RoadsterInfo data = oddity.Roadster.Get().Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| Name                | Elon Musk's Tesla Roadster | string |
| DateTimeUtc         | 2018-02-06T20:45:00.000Z | DateTime |
| DateTimeUnix        | 1517949900| ulong |
| LaunchMassKilograms | 1350| uint |
| LaunchMassPounds    | 2976| uint |
| NoradId             | 43205| uint |
| EpochJd             | 2458350.034756945 | float |
| OrbitType           | heliocentric | string |
| ApoapsisAu          | 1.663758672297947 | float |
| PeriapsisAu         | 0.986099716262586 | float |
| SemiMajorAxisAu     | 127.0029615330308      | float |
| Eccentricity        | 0.2557340267543435| float  |
| Inclination         | 1.077470259063449      | float |
| Longitude           | 317.0963486819207| float |
| PeriapsisArg        | 177.4916429820084| float |
| PeriodDays          | 557.0413458120676      | float |
| SpeedKph            | 77092.668| string |
| SpeedMph            | 47903.148207828| float  |
| EarthDistanceKilometers | 168097955.6757542| float |
| EarthDistanceMiles  | 104451194.81619906| float |
| MarsDistanceKilometers| 145171230.21052805| float |
| MarsDistanceMiles| 90205192.48714602| float |
| Wikipedia| https://en.wikipedia.org/wiki/Elon_Musk%27s_Tesla_Roadster     | string |
| Details| Elon Musk's Tesla Roadster is an electric sports car that served as the dummy payload for the February 2018 Falcon Heavy test flight and is now an artificial satellite of the Sun. Starman, a mannequin dressed in a spacesuit, occupies the driver's seat. The car and rocket are products of Tesla and SpaceX, both companies founded by Elon Musk. This 2008-model Roadster was previously used by Musk for commuting, and is the only consumer car sent into space.| string |