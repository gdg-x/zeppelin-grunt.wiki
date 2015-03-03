## General information
All general data like site description, organizer info, Google Analytics tracking id etc. are moved to `app/_data/[lang]/general/basic.yml`:
```
# Site Settings
title: "GDG DevFest Season 2014"
email: "devfest@gdg.org.ua"
description: "GDG DevFest is a set of events all around the world"
enablePreloader: false   //Enable or disable preloading animation

# Head
metaKeywords: "event, gdg, devfest, google, programming, android, chrome, developers, lviv"
twitterAccount: "@DevFest"
socialImageSrcGooglePlus: "/img/seo/sharing-google-plus.png"
socialImageSrcTwitter: "/img/seo/sharing-twitter.png"
socialImageSrcFacebook: "/img/seo/sharing-facebook.png"

# Organizer Info
organizerName: "GDG Lviv"
organizerAlternateName: "Google Developer Group Lviv"
organizerDescription: "Open and volunteer geek communities who create exciting projects and share experience about Google technology with passion."
organizerEmail: "lviv@gdg.org.ua"
organizerLogo: "/img/seo/organizer-logo.png"
organizerLink: "http://lviv.gdg.org.ua/"

# Documents
c4pUrl: "http://bit.ly/dfua-c4p"
c4pButton: "Become a speaker"

# Varibles
googleAnalyticsTrackingId: "UA-43643469-7"
webtoolsSiteVerification: "b9imDOrFawXaBXCC4r3uJDdswSYcalD-wWpMYhFq-no"
disqusShortName: "devfestua"

# i18n   //New
languages:
  en: English
  uk: Українська
```

## Sections' variables
All sections' variables are moved to corresponding folders. **You can find them according to a general pattern**:
```
   app/_data/[lang]/[page]/[section].yml
```
Or use [this tables](https://github.com/gdg-x/zeppelin-grunt/wiki/Pages'-sections-and-corresponding-data-files).

For instance, variables of *hero section*:
```
heroImage: "hero.jpg"
heroTitle: "GDG DevFest <typeout> 2014"
eventDate: "September - November, 2014"
typeoutTextValues: '"", "Season", "Ukraine", "Germany", "USA"'
typeoutFallback: "Season"
heroButtons:
 - {link: "http://bit.ly/dfua-c4p", text: "Become a speaker"}
 - {permalink: "/#tickets", text: "Buy tickets"}
```
Now defined here `app/_data/[lang]/index/hero.yml`:
```
image: "hero.jpg"   //Renamed
title: "GDG DevFest <typeout> 2014"   //Renamed
eventDate: "September - November, 2014"
typeoutTextValues: '"", "Season", "Ukraine", "Germany", "USA"'
typeoutFallback: "Season"
buttons:   //Renamed
 - {link: "http://bit.ly/dfua-c4p", text: "Become a speaker"}
 - {permalink: "/#tickets", text: "Buy tickets"}
```

**NOTE:** variables' names can be changed. For example: `heroTitle` now is `title`!

## Data files
Use this table to find your data files:

| Project Zeppelin     	| Project Zeppelin Grunt                      	|
|----------------------	|---------------------------------------------	|
| _data/judges.yml     	| app/_data/[lang]/hackathon/judges-data.yml  	|
| _data/organizers.yml 	| app/_data/[lang]/index/organizers-data.yml  	|
| _data/partners.yml   	| app/_data/[lang]/index/partners-data.yml    	|
| _data/schedule.yml   	| app/_data/[lang]/schedule/schedule-data.yml 	|
| _data/sessions.yml   	| app/_data/[lang]/schedule/sessions-data.yml 	|
| _data/speakers.yml   	| app/_data/[lang]/speakers/speakers-data.yml 	|
| _data/team.yml       	| app/_data/[lang]/team/team-data.yml         	|


## Posts
All posts are moved from `_posts` to `app/_i18n/[lang]/_posts` folder