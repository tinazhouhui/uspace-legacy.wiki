[[User]]

## User
### Create user
- method: POST
- endpoint: `/users`

BODY: 
```
{
  email: string,
  email_verified: boolean,
  username: string,
  picture_url: string,
  sub: string   //use this as PK
}
```

### Get user by sub
- method: GET
- endpoint: `/users/:sub`
- should return the user object

### Delete user by id
- method: DELETE
- endpoint: `/users/:sub`
- should return the user object

## Space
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


## Posts
### Create post
- method: POST
- endpoint: `/posts`

BODY: 
```
{
  title: string,
  content: string,
  created_at: date,
  tags: string,
  user_id: string,
  space_id: number??,
}
```

### Get all posts of specific space
- method: GET
- endpoint: `/posts/:space_id`

### Delete post
- method: DELETE
- endpoint: `/posts/:id`
- should return the deleted post object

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