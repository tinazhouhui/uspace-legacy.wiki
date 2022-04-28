
- /spaces: POST, GET
- /spaces/:id GET, DELETE


### Create space
- method: POST
- endpoint: `/spaces`

BODY:
```
{
  name: string,
  description: string
}
```

### Get all spaces
- method: GET
- endpoint: `/spaces`

### Get space details by ID 
- method: GET
- endpoint: `/spaces/:id`

### Delete space by id
- method: DELETE
- endpoint: `/spaces/:id`