**Endpoint:** https://api.spacexdata.com/v2/parts/cores

**Doc:** https://github.com/r-spacex/SpaceX-API/blob/master/docs/core_detail.md

**Example usage:**
```csharp
List<DetailedCoreInfo> allDetailedCores = oddity.DetailedCores.GetAll().Execute();
List<DetailedCoreInfo> coreWithSerial = oddity.DetailedCores.GetAbout("B1042").WithSerial().Execute();
DetailedCoreInfo destroyedBlocks4 = oddity.DetailedCores.GetAll().WithBlock(4).WithStatus(DetailedCoreStatus.Destroyed).Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| CoreSerial | B1041  | string |
| Block| 4 | int? |
| Status | DetailedCoreStatus.Expanded | DetailedCoreStatus?|
| OriginalLaunch | 2017-10-09T12:37:00Z      | DateTime? |
| Missions | Iridium NEXT 21-30, Iridium NEXT 41-50      | List |
| RtlcAttempt| false| bool? |
| RtlsLandings| 0 | uint? |
| AsdsAttempt| true  | bool? |
| AsdsLandings| 1      | uint? |
| WaterLandings | false | bool? |
| Details     | Will fly expendable on Iridium NEXT 41-50 | string |

**Filters:**
 * WithAsdsAttempt(bool)
 * WithAsdsLanding(int)
 * WithBlock(int)
 * WithCoreSerial(string)
 * WithMission(string)
 * WithOriginalLaunch(DateTime)
 * WithRtlsAttempt(bool)
 * WithRtlsLanding(int)
 * WithStatus(DetailedCoreStatus)
 * WithWaterLanding(bool)