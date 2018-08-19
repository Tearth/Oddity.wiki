**Endpoint:** https://api.spacexdata.com/v2/launches

**Doc:** https://github.com/r-spacex/SpaceX-API/blob/master/docs/launches.md

**Example usage:**
```csharp
var allLaunches = oddity.Launches.GetAll().Execute();
var latestLaunch = oddity.Launches.GetLatest().Execute();
var nextLaunch = oddity.Launches.GetNext().Execute();
var launchesWithFilters = oddity.Launches.GetAll().WithRange(DateTime.Now.AddYears(-1), DateTime.Now).Ascending().Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| FlightNumber | 62 | int? |
| MissionName| Iridium NEXT Mission 6 | string |
| LaunchYear| 2018| int?|
| LaunchDateUnix | 1527018478      | ulong? |
| LaunchDateUtc | 2018-05-22T19:47:58Z      | DateTime? |
| LaunchDateLocal| 2018-05-22T12:47:58-08:00 | DateTime? |
| Rocket.Id| RocketId.Falcon9 | RocketId? |
| Rocket.RocketName | Falcon 9      | string |
| Rocket.RocketType| FT      | string |
| Rocket.FirstStage.Cores.CoreSerial | B1043   | string |
| Rocket.FirstStage.Cores.Flight| 2| int?|
| Rocket.FirstStage.Cores.Block| 4| int?|
| Rocket.FirstStage.Cores.Reused| true| bool?|
| Rocket.FirstStage.Cores.LandSuccess| true | string |
| Rocket.FirstStage.Cores.LandingType| LandingType.ASDS | LandingType? |
| Rocket.FirstStage.Cores.LandingVehicle| LandingVehicleType.OCISLY | LandingVehicleType?|
| Rocket.SecondStage.Payloads.PayloadId | Iridium NEXT 6     | string |
| Rocket.SecondStage.Payloads.Reused     | false      | bool?|
| Rocket.SecondStage.Payloads.Customers | Iridium Communications| List |
| Rocket.SecondStage.Payloads.PayloadType | Satellite | string |
| Rocket.SecondStage.Payloads.PayloadMassKilograms     | 4300 | float? |
| Rocket.SecondStage.PayloadsPounds | 9479.9      | float? |
| Rocket.SecondStage.Payloads.Orbit | OrbitType.PO    | OrbitType? |
| Rocket.SecondStage.Payloads.OrbitParameters.ReferenceSystem | ReferenceSystem.Geocentric    | ReferenceSystem? |
| Rocket.SecondStage.Payloads.OrbitParameters.Regime | OrbitRegime.LowEarth    | OrbitRegime? |
| Rocket.SecondStage.Payloads.OrbitParameters.Longitude | 20.5    | float? |
| Rocket.SecondStage.Payloads.OrbitParameters.SemiMajorAxisKilometers | 240000    | float? |
| Rocket.SecondStage.Payloads.OrbitParameters.Eccentricity| 0.55   | float? |
| Rocket.SecondStage.Payloads.OrbitParameters.PeriapsisKilometers | 200000    | float? |
| Rocket.SecondStage.Payloads.OrbitParameters.ApoapsisKilometers | 1000    | float? |
| Rocket.SecondStage.Payloads.OrbitParameters.InclinationDegrees | 15    | float? |
| Rocket.SecondStage.Payloads.OrbitParameters.PeriodMinutes | 10000    | float? |
| Rocket.SecondStage.Payloads.OrbitParameters.LifespanYears | 15    | int? |
| Telemetry.FlightClub | https://www.flightclub.io/result?code=IRD6| string |
| Reuse.Core | true| bool? |
| Reuse.FirstSideCore| false | bool? |
| Reuse.SecondSideCore| false | bool? |
| Reuse.Fairings | false | bool? |
| Reuse.Capsule | false   | bool?|
| LaunchSite.SiteId | LaunchpadId.VafbSlc4e      | LaunchpadId? |
| LaunchSite.SiteName | VAFB SLC 4E      | string |
| LaunchSite.SiteLongName | Vandenberg Air Force Base Space Launch Complex 4E      | string |
| LaunchSuccess | true      | bool? |
| Links.MissionPatch | https://images2.imgbox.com/3d/f9/IHjBUE1f_o.png      | string |
| Links.MissionPatchSmall | https://images2.imgbox.com/f5/da/hz3r2Lni_o.png     | string |
| Links.RedditCampaign | https://www.reddit.com/r/spacex/comments/8ffsgl/iridium6_gracefo_launch_campaign_thread/  | string |
| Links.RedditLaunch | https://www.reddit.com/r/spacex/comments/8kyk5a/rspacex_iridium_next_6_official_launch_discussion/  | string|
| Links.RedditRecovery | https://www.reddit.com/r/spacex/comments/6wk653/b1038_recovery_thread/  | string|
| Links.RedditMedia| https://www.reddit.com/r/spacex/comments/8l9tfz/rspacex_iridium6gracefo_media_thread_videos/  | string |
| Links.Presskit| http://www.spacex.com/sites/spacex/files/iridium6presskit2018521.pdf | string |
| Links.ArticleLink| https://spaceflightnow.com/2018/05/22/rideshare-launch-by-spacex-serves-commercial-and-scientific-customers/  | string |
| Links.Wikipedia| https://en.wikipedia.org/wiki/Gravity_Recovery_and_Climate_Experiment | string |
| Links.VideoLink| https://www.youtube.com/watch?v=I_0GgKfwCSk  | string |
| Details | GFZ arranged a rideshare of GRACE-FO on a Falcon 9 with Iridium following the cancellation of their Dnepr launch contract in 2015. Iridium CEO Matt Desch disclosed in September 2017 that GRACE-FO would be launched on the sixth Iridium NEXT mission. The booster reuse turnaround was a record 4.5 months between flights. | string|

**Filters:**
 * Ascending()
 * Descending()
 * WithBlockNumber(int)
 * WithCapsuleReuse(bool)
 * WithCapsuleSeria(string)
 * WithCoreFlightNumber(int)
 * WithCoreReuse(bool)
 * WithCoreSerial(string)
 * WithCustomer(string)
 * WithFairingsReuse(bool)
 * WthFlightNumber(int)
 * WithLandingType(LandingType)
 * WithLandingVehicle(LandingVehicleType)
 * WithLandSuccess(bool)
 * WithLaunchDateUtc(DateTime)
 * WithLaunchSuccess(bool)
 * WithLaunchYear(int)
 * WithLongSiteName(string)
 * WithOrbit(OrbitType)
 * WithPayloadId(string)
 * WithPayloadType(string)