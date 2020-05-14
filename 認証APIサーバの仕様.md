## Action: Sign up
#### URI: `/api/v1/auth/sign_up`
### [Request]
body: name, email, password

### [Response]
headers: uid  
body: _id, hash_id, name, email, password(hashed)

## Action: Sign in
#### URI: `/api/v1/auth/sign_in`  
### [Request]
body: email, password

### [Response]
headers: uid  
body: _id, hash_id, name, email, password(hashed)

## Actions: Other
#### URI: `/api/v1/guarded/[foo]`
### [Request]
headers: uid

## Action: GraphQL
#### URI: `/api/v1/guarded/graphql`
### [Request]
headers: uid, Content-Type(application/graphql)  
body: GraphQLQuery