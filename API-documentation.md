# GET /v1/find/coffee_shops.json
| params    | mandatory | description                            | example         |
|-----------|-----------|----------------------------------------|-----------------|
| latitude  |     x     | latitude nearby it should be searched  | latitude=52.42  |
| longitude |     x     | longitude nearby it should be searched | longitude=13.42 |

Example
```
curl "http://three-one-one.herokuapp.com/v1/find/coffee_shops.json?latitude=42&longitude=13"
```
```json
{
  "03012": [
    {
      "name": "Spallaforte"
    }
  ],
  "00133": [
    {
      "name": "Cafe Policlinico Tor Vergata"
    },
    {
      "name": "Campus X"
    }
  ]
}
```