**Endpoint:** https://api.spacexdata.com/v2/info

**Doc:** https://github.com/r-spacex/SpaceX-API/blob/master/docs/company_info.md

**Example usage:**
```csharp
CompanyInfo data = oddity.Company.GetInfo().Execute();
```

| Field               | Example value | Type |
| --------------------|:--------------|:-----|
| Name                | SpaceX | string |
| Founder             | Elon Musk| string |
| Founded             | 2002      | uint? |
| Employees           | 7000      | uint? |
| Vehicles            | 3      | uint? |
| LaunchSites        | 3      | uint? |
| TestSites          | 1      | uint? |
| Ceo       | Elon Musk | string |
| Cto       | Elon Musk | string |
| Coo       | Gwynne Shotwell | string |
| CtoPropolusion     | Tom Mueller      | string |
| Valuation           | 15000000000      | ulong? |
| Headquarters.Address| Rocket Road      | string |
| Headquarters.City   | Hawthorne      | string |
| Headquarters.State  | California      | string |
| Summary             | SpaceX designs, manufactures and launches advanced rockets and spacecraft. The company was founded in 2002 to revolutionize space technology, with the ultimate goal of enabling people to live on other planets. | string |