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