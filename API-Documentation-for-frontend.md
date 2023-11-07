# Routes
For production please change MONGO_URL in .env to the link provided in important things page column prod.  
For testing purpose please change MONGO_URL in .env to the link provided in important things page column dev.
# Schedule Route
## POST /api/schedule/add
Add sport schedule into db
```js
body =
        {
        "datetime": "datetime.datetime",
        "sport": [{
            "sport_id": int,
            "sport_name": str,
            "is_ceremonies": bool,
            "sport_type": [
                {
                    "type_id": int,
                    "type_name": str,
                    "status": ENUM('CEREMONIES', 'COMPETITIVE', 'TROPHY', 'RECORDED') -> str
                },
                {
                    "type_id": int,
                    "type_name": str,
                    "status": ENUM('CEREMONIES', 'COMPETITIVE', 'TROPHY', 'RECORDED') -> str
                }
            ]}]
    }
```
## GET /api/schedule/all
return all schedule with temporary field of sport_status
```js
{
    "schedule_list": [
        {
            "datetime": "2024-07-24T00:00:00",
            "sport": [
                {
                    "sport_id": 0,
                    "sport_name": "Ceremonies",
                    "sport_type": [],
                    "sport_status": null
                },
                {
                    "sport_id": 1,
                    "sport_name": "Archery",
                    "sport_type": [],
                    "sport_status": null
                },
                {
                    "sport_id": 19,
                    "sport_name": "Football",
                    "sport_type": [
                        {
                            "type_id": 0,
                            "type_name": "0",
                            "status": "COMPETITIVE"
                        }
                    ],
                    "sport_status": "COMPETITIVE"
                }, ...
            ]
        },
        ....
        ]
}
```
## GET /api/schedule/sport
return all sport
```js
{
    "sport_list": [
        {
            "sport_id": 0,
            "sport_name": "Ceremonies",
            "sport_icon": [svg path]
        },
        {
            "sport_id": 1,
            "sport_name": "Football"
            "sport_icon": [svg path]
        },
        {
            "sport_id": 2,
            "sport_name": "Archery"
            "sport_icon": [svg path]
        },
        {
            "sport_id": 3,
            "sport_name": "Artistic Gymnastics"
            "sport_icon": [svg path]
        },
        ...
        ]
}
```
# Record Route
## GET /api/record/detail/{sport_id}
Retrieve sport detail by sport ID and match it with schedule data.
```js
{
    "sport_id": 1,
    "sport_name": "Archery",
    "sport_types": [
        {
            "type_id": 1,
            "type_name": "Individual Men's",
            "competition_date": "2024-07-27",
            "participating_country_count": 40,
            "participating_countries": [
                "Mexico",
                "Taiwan, Province of China",
                "India",
                "Egypt",
                "Spain",
                ...
            ]
        },
        {
            "type_id": 2,
            "type_name": "Individual Women's",
            "competition_date": "2024-07-27",
            "participating_country_count": 38,
            "participating_countries": [
                "Mexico",
                "India",
                "Chad",
                ...
            ]
        },
        ...
    ]
}
```
## POST /api/record/verify
Record medal verification if it meets any restrictions and warn accordingly
return a message dict: warning, message in this order or HTTP400 if invalid
```
message = {"Message": "Successful",
           "Warning": "Appear if message have warning",
           "Monosport": "Appear if have message only 1 participant"}
```
```js
body = {
     "sport_name": str,
     "participants": [
         {
            "country": str,
            "medal":{
              "gold": int,
              "silver": int,
              "bronze": int
            }
         }
     ]
}
```
## POST /api/record/medal/update
Update medal allocation in sota database
```js
body = {
    "sport_id": 1,
    "sport_type_id": 1,
    "participants": [
        {
            "country": "AU",
            "medal": {
                        "gold": 0,
                        "silver": 1,
                        "bronze": 1
                   }
        },
                   {
                     "country": "BD",
                     "medal": {
                              "gold": 4,
                              "silver": 1,
                              "bronze": 0
                              }
                   },
                   {
                     "country": "BE",
                     "medal": {
                              "gold": 1,
                              "silver": 0,
                              "bronze": 0
                              }
                   }
                        ]
}

```
## GET /api/record/medal/load/{sport_id}
Load medal allocation in sota database
```js
{
    "sport_id": 1,
    "sport_name": "Archery",
    "sport_types": [
        {
            "type_id": 1,
            "type_name": "Individual Men's",
            "participating_country_count": 40,
            "competition_date": "2024-07-27",
            "participants": [
                {
                    "country_code": "US",
                    "country_name": "United States",
                    "gold": 0,
                    "silver": 0,
                    "bronze": 1
                },
                {
                    "country_code": "CN",
                    "country_name": "China",
                    "gold": 1,
                    "silver": 0,
                    "bronze": 0
                },
                {
                    "country_code": "AU",
                    "country_name": "Australia",
                    "gold": 0,
                    "silver": 1,
                    "bronze": 1
                }
            ]
      },
      {
            "type_id": 2,
            "type_name": "Individual Women's",
            "participating_country_count": 38,
            "competition_date": "2024-07-27",
            "participants": [
                {
                    "country_code": "US",
                    "country_name": "United States",
                    "gold": 1,
                    "silver": 0,
                    "bronze": 0
                },
                {
                    "country_code": "CN",
                    "country_name": "China",
                    "gold": 0,
                    "silver": 0,
                    "bronze": 1
                },
                {
                    "country_code": "AU",
                    "country_name": "Australia",
                    "gold": 10,
                    "silver": 100,
                    "bronze": 1000
                }
              ]
           }, ...
         ]
}
```
