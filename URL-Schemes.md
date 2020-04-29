# ARCS URL Paths

Key concepts:
- Paths rely on the app, but may handoff to another or call another in a view
- Keep apps specific to a task

# Meta URL Schemes
## Dev variant site
https://dev.medborgarforskning.se/

## Production URL
https://medborgarforskning.se/

# Django App URL Schemes

## Projects
https://medborgarforskning.se/projects/
https://medborgarforskning.se/project/<projectID>/


### Projects App Models 
Objective to to make this reusable - match CitSci Metadata Groups EU-Citizen Science and extended with ARCS additional fields
# Database information
#### Project Model -TODO move to db schema
  creator = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    dateCreated = models.DateTimeField('Created date', auto_now=True)
    dateUpdated = models.DateTimeField('Updated date', auto_now=True)
    origin = models.CharField(max_length=100)
    # Basic Project Information
    name = models.CharField(max_length=200)
    aim = models.CharField(max_length=2000)
    description = models.CharField(max_length=3000)
    keywords = models.ManyToManyField(Keyword)
  status = models.ForeignKey(Status, on_delete=models.CASCADE)
    start_date = models.DateTimeField('Start date',null=True, blank=True)
    end_date = models.DateTimeField('End date',null=True, blank=True)
    topic = models.ManyToManyField(Topic)
    url = models.CharField(max_length=200)
    # Contact person info
    author = models.CharField(max_length=100, null=True, blank=True)
    author_email =  models.CharField(max_length=100)
    # Images and communications
    image1 = models.ImageField(upload_to='images/', max_length=300)
    imageCredit1 = models.CharField(max_length=300, null=True, blank=True)
    # image2 = models.ImageField(upload_to='images/', max_length=300,null=True, blank=True)
    imageCredit2 = models.CharField(max_length=300)
    image3 = models.ImageField(upload_to='images/', max_length=300,null=True, blank=True)
    imageCredit3 = models.CharField(max_length=300, null=True, blank=True)
    # Geography
    latitude = models.DecimalField(max_digits=9,decimal_places=6)
    longitude = models.DecimalField(max_digits=9,decimal_places=6)
    country = CountryField()
    # Personal and Organizational Affiliates
    host = models.CharField(max_length=200)
    # Supplementary information for Citizen Science
    howToParticipate = models.CharField(max_length=2000)
    doingAtHome      = models.BooleanField(null=True, default=False)
    equipment = models.CharField(max_length=2000)
    # Funding
  fundingBody = models.ForeignKey(FundingBody, on_delete=models.CASCADE,null=True, blank=True)
    fundingProgram = models.CharField(max_length=500)
    # Origin information
  originDatabase = models.ForeignKey(OriginDatabase, on_delete=models.CASCADE,null=True, blank=True)
    originURL = models.CharField(max_length=200)
    originUID = models.CharField(max_length=200)


## Users - aka People
https://medborgarforskning.se/profile
https://medborgarforskning.se/profile/<userid>
https://medborgarforskning.se/profile/<userid>/settings
https://medborgarforskning.se/profile

### Users - Models - move to DB schema & merge model
- CustomUsers Model
--username (built in - do not make public - used as login option)
-- UUID - for profile unique ID not tied to database ID
-- ORCID - 
-- First Name
-- Last Name
-- Affiliation (one or more possible)
-- URLs (one or more possible) Limit to (5? links - depending on design layout impact. use in personal profile)
-- Image field - store reference to their uploaded image
-- Image field metadata


## authentication
https://medborgarforskning.se/accounts/login
https://medborgarforskning.se/accounts/logout
https://medborgarforskning.se/accounts/signup
https://medborgarforskning.se/accounts/email




## Static and Media
https://medborgarforskning.se/static/
https://medborgarforskning.se/static/img
https://medborgarforskning.se/static/css
https://medborgarforskning.se/static/script

https://medborgarforskning.se/media # user uploaded media


## Publications
https://medborgarforskning.se/publications
- shows all publications

https://medborgarforskning.se/publications/articles
- shows papers

https://medborgarforskning.se/publications/books

https://medborgarforskning.se/

#Products - Models
1. Papers
    
2. 


## Blog

``https://medborgarforskning.se/blog``

- paginated list of posts

``https://medborgarforskning.se/blog/<YYYY>/<MM>/<DD>/<Title>``

``https://medborgarforskning.se/blog/<YYYY>/<MM>/<DD>``

- posts from this day

``https://medborgarforskning.se/blog/<YYYY>/<MM>``

- posts from this month

``https://medborgarforskning.se/blog/<YYYY>``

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
https://medborgarforskning.se/search/
https://medborgarforskning.se/search/results


## Map
https://medborgarforskning.se/visuals/
https://medborgarforskning.se/visuals/map
https://medborgarforskning.se/visuals/graph


## API
https://medborgarforskning.se/api/
https://medborgarforskning.se/api/list/ #lists api
https://medborgarforskning.se/api/<api name>/<version>
