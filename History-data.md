**Endpoint:** https://api.spacexdata.com/v2/info/history

**API wiki:** https://github.com/r-spacex/SpaceX-API/wiki/Company-Info

**Example usage:**
```csharp
List<HistoryEvent> data = oddity.Company.GetHistory().WithRange(DateTime.Now.AddYears(-2), DateTime.Now).Descending().Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| title               | Pad Abort Test| string |
| event_date_utc      | 2015-05-06T13:00:00Z| DateTime? |
| flight_number       | 1 | uint? |
| details             | Crew Dragon tests launch abort system, which can provide astronauts with escape capability all the way to orbit.| string |
| links.reddit        | https://www.reddit.com/r/spacex/comments/3527zv/official_video_pad_abort_test_2015/      | string |
| links.article       | https://spaceflightnow.com/2015/04/21/dragon-pad-abort-test-set-for-early-may/      | string |
| links.wikipedia     | https://en.wikipedia.org/wiki/Pad_abort_test      | string |

**Filters:**
 * WithRange(DateTime, DateTime)
 * WithFlightNumber(int)
 * Ascending()
 * Descending()