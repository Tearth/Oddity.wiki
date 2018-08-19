**Endpoint:** https://api.spacexdata.com/v2/info/history

**Doc:** https://github.com/r-spacex/SpaceX-API/blob/master/docs/company_info.md

**Example usage:**
```csharp
List<HistoryEvent> data = oddity.Company.GetHistory().WithRange(DateTime.Now.AddYears(-2), DateTime.Now).Descending().Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| Title               | Pad Abort Test| string |
| EventDateUtc      | 2015-05-06T13:00:00Z| DateTime? |
| Flight_number       | 1 | uint? |
| Details             | Crew Dragon tests launch abort system, which can provide astronauts with escape capability all the way to orbit.| string |
| Links.Reddit        | https://www.reddit.com/r/spacex/comments/3527zv/official_video_pad_abort_test_2015/      | string |
| Links.Article       | https://spaceflightnow.com/2015/04/21/dragon-pad-abort-test-set-for-early-may/      | string |
| Links.Wikipedia     | https://en.wikipedia.org/wiki/Pad_abort_test      | string |

**Filters:**
 * WithRange(DateTime, DateTime)
 * WithFlightNumber(int)
 * Ascending()
 * Descending()