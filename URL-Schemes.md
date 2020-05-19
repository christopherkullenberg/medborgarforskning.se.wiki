# ARCS URL Paths

Key concepts:
- Paths rely on the app, but may handoff to another or call another in a view
- Keep apps specific to a task

# Meta URL Schemes
## Dev variant site
`https://dev.medborgarforskning.se/`

## Production URL
`https://medborgarforskning.se/`

# Django App URL Schemes

## Projects
`https://medborgarforskning.se/projects/`

`https://medborgarforskning.se/project/<projectID>/`


### Projects App Models 
Objective to to make this reusable - match CitSci Metadata Groups EU-Citizen Science and extended with ARCS additional fields
# Database information
`https://medborgarforskning.se/project/`

`https://medborgarforskning.se/project/add/`

`https://medborgarforskning.se/project/search/`

`https://medborgarforskning.se/project/<int:pk>/`

## Users - aka People
`https://medborgarforskning.se/profile`

`https://medborgarforskning.se/profile/<userid>`

`https://medborgarforskning.se/profile/<userid>/settings`

`https://medborgarforskning.se/profile`


## authentication
`https://medborgarforskning.se/accounts/login`

`https://medborgarforskning.se/accounts/logout`

`https://medborgarforskning.se/accounts/signup`

`https://medborgarforskning.se/accounts/email`




## Static and Media
`https://medborgarforskning.se/static/`

`https://medborgarforskning.se/static/img`

`https://medborgarforskning.se/static/css`

`https://medborgarforskning.se/static/script`

https://medborgarforskning.se/media # user uploaded media


## Publications
`https://medborgarforskning.se/publications`

- shows all publications

`https://medborgarforskning.se/publications/articles`

- shows papers

`https://medborgarforskning.se/publications/books`

#Products - Models
1. Papers
    
2. 


## Blog

`https://medborgarforskning.se/blog`

- paginated list of posts

`https://medborgarforskning.se/blog/<YYYY>/<MM>/<DD>/<Title>`

`https://medborgarforskning.se/blog/<YYYY>/<MM>/<DD>`

- posts from this day

`https://medborgarforskning.se/blog/<YYYY>/<MM>`

- posts from this month

`https://medborgarforskning.se/blog/<YYYY>`

- posts from this year

### Blog - Models - move to DB schema and merge

1. BlogPost
2. BlogAuthor -> USER mapped


## Static Pages
1. Page
2. PageAuthor
3. Tags
4. Categories



## Search
`https://medborgarforskning.se/search/`

`https://medborgarforskning.se/search/results`


## Map
`https://medborgarforskning.se/visuals/`

`https://medborgarforskning.se/visuals/map`

`https://medborgarforskning.se/visuals/graph`


## API
`https://medborgarforskning.se/api/`

`https://medborgarforskning.se/api/list/ #lists api`

`https://medborgarforskning.se/api/<api name>/<version>`
