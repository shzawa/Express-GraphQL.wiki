## Action: Sign up
#### URI: `/api/v1/auth/sign_up`
### [request]
body: name, email, password

### [response]
headers: uid  
body: _id, hash_id, name, email, password(hashed)

## Action: Sign in
#### URI: `/api/v1/auth/sign_in`  
### [request]
body: email, password

### [response]
headers: uid  
body: _id, hash_id, name, email, password(hashed)

## Actions: Other
#### URI: `/api/v1/guarded/[foo]`
### [request]
headers: uid
