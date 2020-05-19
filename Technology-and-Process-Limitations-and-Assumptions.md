# ARCS Portal Technology Limits and Assumptions

## Technology limits and assumptions

### Django Assumptions and Limits
The translation scheme of Django assumes English by default, switching to a language other than English by default is possible, but additional code might be needed. Details available via [Django documentation on translations limits and assumptions](https://docs.djangoproject.com/en/2.2/topics/i18n/translation/#using-a-non-english-base-language).

* Currently the django dumpdata does not handle UTF-8 by default for .json dumps. However, the xml option does support UTF-8. 


### Process limits and assumptions
ARCS initial launch is focused to ARCS specific portal deliverables, future plans for more generalized processes outlined in ARCS+.