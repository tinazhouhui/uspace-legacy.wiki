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