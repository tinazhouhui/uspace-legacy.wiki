## Users
[[User]]

## Spaces
[[Space]]

## Posts
[[Posts]]
- /posts: POST
- /posts/:space_id: GET, DELETE

## Comments
[[Comments]]
- /comments: POST
- /comments/:id: DELETE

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