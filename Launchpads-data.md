**Endpoint:** https://api.spacexdata.com/v2/launchpads

**Doc:** https://github.com/r-spacex/SpaceX-API/blob/master/docs/launchpad.md

**Example usage:**
```csharp
List<LaunchpadInfo> allLaunchpads = oddity.Launchpads.GetAll().Execute();
LaunchpadInfo launchpad = oddity.Launchpads.GetAbout(LaunchpadId.CcafsSlc40).Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| Id| LaunchpadId.KscLc39a| LaunchpadId? |
| FullName | Kennedy Space Center Historic Launch Complex 39A | string |
| Status              | LaunchpadStatus.Active | LaunchpadStatus?|
| Location.Name | Cape Canaveral      | string |
| Location.Region | Florida      | string |
| Location.Latitude | 28.6080585 | float? |
| Location.Longitude | -80.6039558      | float? |
| VehiclesLaunched | Falcon 9      | List |
| Details | NASA historic launch pad that launched most of the Saturn V and Space Shuttle missions. Initially for Falcon Heavy launches, it is now launching all of SpaceX east coast missions due to the damage from the AMOS-6 anomaly. After SLC-40 repairs are complete, it will be upgraded to support Falcon Heavy, a process which will take about two months. In the future it will launch commercial crew missions and the Interplanetary Transport System.      | string |