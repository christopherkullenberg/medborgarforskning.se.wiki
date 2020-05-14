Models refactor WIP  

******Project App******  
#ProjectSubmission  
'''Placeholder before a project is approved for inclusion in the full project database.  
By default these will not be visible and only have a set of minimal fields required.  
Once approved the submission will be converted to a Project and the submission automatically flagged for   deletion.'''  
ProjectID  
SubmissionStatus (draft, submitted, approved)  
submittedby  
projectName  
projectAim  
projectDescription  


#Project  
'''For the project we want to set a directory path for the project that is not the user's directory for file   uploads, but similar to  

`def user_directory_path(instance, filename):  `  

    `# file will be uploaded to MEDIA_ROOT / user_<id>/<filename>`  
    `return 'user_{0}/{1}'.format(instance.user.id, filename)`  

`class MyModel(models.Model):`  
    `upload = models.ImageField(upload_to = user_directory_path)'''`  

'''Projects that have been approved will be stored as a project object. Project Objects are enabled for the API   exchange by default.""  
projectID/GUID  
projectVersionHash # use for verifying against multiple databases to check that all changes propagate and   versions.  
wikidataMatchID  
originDatabase = models.ForeignKey(OriginDatabase, on_delete=models.CASCADE,null=True, blank=True)  
originURL = models.CharField(max_length=200)  
originUID = models.CharField(max_length=200)  
dateProjectRecordCreated = models.DateTimeField('Created date', auto_now=True)  
dateProjectRecordUpdated = models.DateTimeField('Updated date', auto_now=True)  
primaryimage - images = models.ImageField(upload_to='images/', max_length=300) #note we want to use a directory   per projectID  
primaryImageCredit -   
projectName = models.CharField(max_length=200)  
start_date = models.DateTimeField('Start date',null=True, blank=True)  
end_date = models.DateTimeField('End date',null=True, blank=True)  
LocationID  
projectAim = models.CharField(max_length=2000)  
projectDescription = models.CharField(max_length=3000)  
projectKeywords = models.ManyToManyField(Keyword)  
projectStatus = models.ForeignKey(Status, on_delete=models.CASCADE)  
submittedby - models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)  
dateSubmitted  
approvedby  
dateApproved  
socialMediaHandles (ForeignKey)  
author = models.CharField(max_length=100, null=True, blank=True)  
author_email =  models.CharField(max_length=100)  
projectUrl = models.CharField(max_length=200)  
image  
image credit  
ProjectUrl  
country = CountryField()  
Project host - host = models.CharField(max_length=200)  
Project host contact  
Project host contact email  
Project contact  
Project contact email  
affiliatedOrganisation (Manytomany - links to Affiliations which is an organization and relationship type)  



howToParticipate = models.CharField(max_length=2000)  
Participation tasks  
Difficulty  
Participant Age  
Equipment  
topic = models.ManyToManyField(Topic)  

#FundingProgram  
fundingProgrammeID  
fundingProgrammeName - fundingProgram = models.CharField(max_length=500)  
fundingProgramme Description -  
fundingBody = models.ForeignKey(Organizations, on_delete=models.CASCADE,null=True, blank=True) - link to   Organization model entry (ei. US Federal sponsor, SV sponsors)  

#originDatabase  
'''by default this will be the site ID. Adding additional URLs enable new projects for the metadata exchange.A   shut'''  
originDatabaseID  
originName = models.CharField(max_length=100)  
originDatabaseApiUrl  
originApiSecret  
originApiVersion  
originApiExchangeMode #AutomatedExchangeEnabled - full exchange no review, ModeratedExchangeEnabled - full   exchange, but project changes do not propagate until reviewed.''' # could use more discussion on tweaks for the   states  
  
  
#keywords  
keyword  
WikidataMatchID  
  
#ProjectStatus  
activityStatus #states the project may be in from  
  
#ProjectTasks  
  
#ProjectSponsors  
  
#projectIntendedOutcomes  
  
#projectParticipantAge  
  
#Event  
'''single point in time'''  
EventID  
EventName  
EventStartDatetime  
EventEndDatetime  
FeaturedImage  
Description  
Locaction (Physcical, Online)  
  
#EventSeries  
'''collection of events related by a label'''  
   
#Regions (namespaced list)  
##UNRegions  
##SVRegions  
##allCountries  
  
#Locations  
LocationID  
WikidataMatchID  
Type (physical, Online)  
locationControl (UNRegions, SVRegions)  
locationName  
coordPOILatitude  
coordPOILongitude    
coordCentroidLatitude  
coordCentroidLongitude  
geographicExtent (geojson centroid and boundary)  
  
#SocialMediaHandles  
-FacebookPage  
-TwitterHandle  
-Instagram  
-BlogURL  
  
******Users App******  
#Person (User)  
-PersonID  
-username (built in - do not make public - used as login option)
-- UUID - for profile unique ID not tied to database ID
-WikidataMatchID  
-ORCID  
-First Name  
-Last Name  
- Affiliation (one or more possible)
-Permissions_Roles  

#Profile
-- URLs (one or more possible) Limit to (5? links - depending on design layout impact. use in personal profile)
-- Image field - store reference to their uploaded image
-- Image field metadata
  
  
******Publicaitons App******  
#Publication  
-PublicationID   
-WikidataMatchID  
-Publication Title  
-Publiction Authors  
    ##Paper  
    -PaperDOI  
  
    ##Book  
    ##Blog    
    ##Generic  


******Organizations App******  
#Organization  
-OrganizationID  
-WikidataMatchID  
-Description  
-homepageURL  
-socialmediahandle (ForeignKey)  
-LogoImageField  
-ProjectAffiliations (ManyToManyField)  

#Affiliations  
OrganizationID (ForeignKey)  
ProjectID (ForeignKey)  
AffiliationRole (Funder, Host Institution,)  
  
#AffiliationTypes  
  

******StaticPages App******  
#pages  
-PageID  
-PageSlug = models.SlugField()  
  title = models.CharField(max_length=100, default='title')  
  published = models.DateField()  
  content = models.TextField()  
  tags = TaggableManager()  
  parentpage  
  subpage  

******WorkPackages App******  
#WorkPackage    
-Themes (one to many)  
  
#Theme  
-themeTitle  
-themeText  
-themeRelatedPapers  
-themeTags  
  