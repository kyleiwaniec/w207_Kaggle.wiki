###This probably falls under the EXTERNAL DATA category and we won't be able to use it. But maybe a future effort...###
www.factual.com has an API for reverse geocoding that also returns nearby places, categories, and distance.
This might be an interesting feature to add. In this example, vandalism occurred ~15 meters from a liquor store.

The OAuth API has a limit of 10,000 requests per day. between the three of us, we could request all the data points in a few days.

| Dates | Category | Descript | Day Of Week | Pd District | Resolution | Address | X | Y | 
|-------|----------|----------|-------------|-------------|------------|---------|---|---|
| 5/13/15 10:30:00 PM | VANDALISM | MALICIOUS MISCHIEF, VANDALISM OF VEHICLES | Wednesday | TENDERLOIN | NONE | TURK ST / JONES ST | -122.412414 | 37.783004 |

http://api.v3.factual.com/t/places-us?geo={$circle:{$center:37.783004,-122.412414],$meters:20}}&KEY=pPXqorR7yo8QVFPdrJ05ePvwAZCR5sa7y1ZUxUlU
```
{
  "version": 3,
  "status": "ok",
  "response": {
    "data": [{
      "address": "201 Jones St",
      "category_ids": [150],
      "category_labels": [
        ["Retail", "Food and Beverage", "Beer, Wine and Spirits"]
      ],
      "country": "us",
      "factual_id": "1f3c560c-bfa6-4de9-a522-0da870909fd7",
      "fax": "(406) 682-5674",
      "latitude": 37.783015,
      "locality": "San Francisco",
      "longitude": -122.412585,
      "name": "G & H Liquors & Grocery",
      "neighborhood": ["Civic Center", "NOMA", "Tenderloin"],
      "postcode": "94102",
      "region": "CA",
      "tel": "(415) 776-9285",
      "$distance": 15.077441
    }],
    "included_rows": 1
  }
}
```