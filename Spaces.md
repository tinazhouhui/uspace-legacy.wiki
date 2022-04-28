## Spaces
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


## Space collaborators (USerSpaceRole)
### Create a space collaborator
- method: POST
- endpoint: `/spaces/:id/collaborator`

BODY: 
```
{
  user_id: string,
  role: string ("creator" | "viewer")
}
```

### Delete space collaborator
- method: DELETE
- endpoint `spaces/:id/collaborator/:user_id