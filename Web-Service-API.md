## Overview  
This web service provide services on read, edit, add and remove the game publisher data.

## Common Components that apply many endpoints
Accepted content-types for representations of data for request: ```JSON format```  
Common request header: /api/data/{request}  
Request parameters: request, specific information 

Common response status codes:  
Status code ```200``` : Success to send request.  
Status code ```400``` : Missing data or invalid formatting of data files.  
Status code ```404``` : Request not found.  
Status code ```405``` : Request was not supported on the target source.  
Status code ```409``` : When the request have a conflict with the data.  
Status code ```415``` : Rejecting the request from unsupported format of data.  

## Document of endpoints and the HTTP methods
- ```GET /api/data/``` : Return all data.
- ```PATCH /api/data/edit/{data}``` : Edit the record data.
- ```POST /api/data/add/{date}``` : Add a new record of data.
- ```DELETE /api/data/remove/{data}``` : Delete the record from data.

## Example request/response for each endpoint
- GET /api/data/  

request:  -  
respond:   
```
{
    "success": "true",
    "data": [
        {
            "game_id": 1,
            "game_name": "Panzer Tactics",
            "published_year": 2007,
            "game_type": "Strategy",
            "publisher_id": 1
        },
        {
            "game_id": 2,
            "game_name": "Boulder Dash: Rocks!",
            "published_year": 2007,
            "game_type": "Puzzle",
            "publisher_id": 1
        },
        ... (All data)
    ]
}
``` 
------------------------ 
- PATCH /api/data/edit/{}  

request:  
```
{
    "game_id": 11,
    "game_name": "RageZ",
    "published_year": 2012,
    "game_type": "Strategy",
    "publisher_id": 1
}
```
respond:  
```
{
    "success": "true",
    "changed_data": [
        {
            "game_id": 11,
            "game_name": "RageZ",
            "published_year": 2012,
            "game_type": "Strategy",
            "publisher_id": 1
        }
    ]
}
``` 
------------------------ 
- POST /api/data/add/{}  

request:  
```
{
    "game_name": "New Game",
    "published_year": 2022,
    "game_type": "Shooter",
    "publisher_id": 27
}
```
respond:   
```
{
    "success": "true",
    "added_data": [
        {
            "game_id": 61,
            "game_name": "New Game",
            "published_year": 2022,
            "game_type": "Shooter",
            "publisher_id": 27
        }
    ]
}
```
------------------------ 
- DELETE /api/data/remove/{}  

request:  
```
{
    "game_id": 49,
    "game_name": "Bookworm",
    "published_year": 2009,
    "game_type": "Puzzle",
    "publisher_id": 42
}
```
respond:  
```
{
    "success": "true",
    "deleted_data": [
        {
            "game_id": 49,
            "game_name": "Bookworm",
            "published_year": 2009,
            "game_type": "Puzzle",
            "publisher_id": 42
        }
    ]
}
``` 

