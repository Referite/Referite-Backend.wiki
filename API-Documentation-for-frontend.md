# Routes
For production please change MONGO_URL in .env to the link provided in important things page column prod.</br>
For testing purpose please change MONGO_URL in .env to the link provided in important things page column dev.
## POST /api/schedule/add
Add sport schedule into db
```js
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
            "datetime": "2021-10-10T00:00:00",
            "sport": [
                {
                    "_id": null,
                    "revision_id": null,
                    "sport_id": 2,
                    "sport_name": "Archery",
                    "sport_type": [
                        {
                            "_id": null,
                            "revision_id": null,
                            "type_id": 1,
                            "type_name": "Individual",
                            "status": "RECORDED"
                        },
                        {
                            "_id": null,
                            "revision_id": null,
                            "type_id": 2,
                            "type_name": "Team",
                            "status": "RECORDED"
                        }
                    ],
                    "is_ceremonies": false,
                    "sport_status": "RECORDED"
                }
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
            "sport_id": 1,
            "sport_name": "Football"
        },
        {
            "sport_id": 2,
            "sport_name": "Archery"
        },
        {
            "sport_id": 3,
            "sport_name": "Artistic Gymnastics"
        },
        ...
        ]
}
```