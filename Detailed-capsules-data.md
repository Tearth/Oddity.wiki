**Endpoint:** https://api.spacexdata.com/v2/parts/caps

**API wiki:** https://github.com/r-spacex/SpaceX-API/wiki/Capsule-Detail

**Example usage:**
```csharp
List<DetailedCapsuleInfo> allDetailedCapsules = oddity.DetailedCapsules.GetAll().Execute();
List<DetailedCapsuleInfo> allCapsulesWithTwoLandings = oddity.DetailedCapsules.GetAll().WithLandingsCount(2).Execute();
DetailedCapsuleInfo capsuleWithSerial = oddity.DetailedCapsules.GetAbout().WithSerial("C103").Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| CapsuleSerial | C106 | string |
| CapsuleId| CapsuleId.Dragon1 | CapsuleId?|
| Status| DetailedCapsuleStatus.Active| DetailedCapsuleStatus?|
| OriginalLaunch| 2014-09-21T05:52:00Z      | DateTime? |
| Missions | SpaceX CRS-4, SpaceX CRS-11     | List |
| Landings | 2| uint? |
| Type | Dragon 1.1| string |
| Details | First Dragon capsule to be reused     | string |

**Filters:**
 * WithCapsuleId(CapsuleId)
 * WithCapsuleSerial(string)
 * WithCapsuleType(string)
 * WithLandingsCount(int)
 * WithMission(string)
 * WithOriginalLaunch(DateTime)
 * WithStatus(DetailedCapsuleStatus)