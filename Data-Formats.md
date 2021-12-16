# Data Formats
## TSV files
The earth frequencies data is managed through `.tsv` files in this repository.
These contain the source of truth data used to generate the allocation charts.

They are located in the `data/allocation-tables` folder.

Each subfolder within contains a `allocations.txt` file. These files are tab delimited.
This file has the following fields:
```bash
Region	Sub-table	lower_frequency	upper_frequency	Category	Service	Footnotes
```
Where:
- `Region`: The region. This can be a country or ITU region (`us`, `ITU` etc etc)
- `Sub-table`: An optional sub region
- `lower_frequency`: the lower frequency range (inclusive)
- `upper_frequency`: the upper frequency (not inclusive)
- `Category`: a specifier for the category of service used
- `Service`: name for the service. Ex: "FIXED", "MOBILE"
  NOTE: For services that are a primary service, a convention is to write them in call caps (ex: "FIXED")
   For secondary services, use title case (ex: "Radio Astronomy").
- `Footnotes`

## JSON files
These TSV files are built and converted to JSON files which are used for the visual representation of the data in the earth frequencies app.

The current format is:
```javascript
{
  region: 'us',
  subRegion: 'non-governmnent',
  parentRegion: 'itu1',
  year: 2016,
  meta: {
    total: 1000
  },
  entries: [{
    band: {
      lower: 37500,
      upper: 382500,
    },
    allocations: [{
      service: 'FIXED',
      primary: true
    }, {
      service: 'MOBILE',
      primary: true
    }, {
      service: 'Rado Astronomy',
      primary: false
    }],
    bandnotes: '',
    footnotes: ['5.123A']
  }]
}
```

The building of this data is automated through a converter.
More details on that later.