All the user routes:
- /user: POST
- /users/:sub: GET, DELETE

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