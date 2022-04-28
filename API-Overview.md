## Users
[[User]]

## Spaces
[[Space]]

## Posts
[[Posts]]

## Comments
### Create comment
- method: POST
- endpoint: `/comments`

BODY: 
```
{
 content: string,
  user_id: string,
  post_id: string
}
```

### Delete comment by id
- method: DELETE
- endpoint: `/comments/:id`
- should return the deleted post object

## Space collaborators (USerSpaceRole)
### Create a space collaborator
- method: POST
- endpoint: `/spaces/:id/collaborator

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