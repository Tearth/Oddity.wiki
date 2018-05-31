**Endpoint:** https://api.spacexdata.com/v2/info

**API wiki:** https://github.com/r-spacex/SpaceX-API/wiki/Company-Info

**Example usage:**
```csharp
CompanyInfo data = oddity.Company.GetInfo().Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| name                | SpaceX | string |
| founder             | Elon Musk| string |
| founded             | 2002      | uint? |
| employees           | 7000      | uint? |
| vehicles            | 3      | uint? |
| launch_sites        | 3      | uint? |
| test_sites          | 1      | uint? |
| ceo       | Elon Musk | string |
| cto       | Elon Musk | string |
| coo       | Gwynne Shotwell | string |
| cto_propolusion     | Tom Mueller      | string |
| valuation           | 15000000000      | ulong? |
| headquarters.address| Rocket Road      | string |
| headquarters.city   | Hawthorne      | string |
| headquarters.state  | California      | string |
| summary             | SpaceX designs, manufactures and launches advanced rockets and spacecraft. The company was founded in 2002 to revolutionize space technology, with the ultimate goal of enabling people to live on other planets. | string |