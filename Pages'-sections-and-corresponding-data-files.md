Sections' variables are moved to corresponding folders. **You can find them according to a general pattern**:
```
   app/_data/[lang]/[page]/[section].yml
```
Or use tables defined below.

## General

| Include                               	| Data file                               	|
|---------------------------------------	|-----------------------------------------	|
| {% include general/head.html %}       	| app/_data/[lang]/general/basic.yml      	|
| {% include general/navigation.html %} 	| app/_data/[lang]/general/navigation.yml 	|
| {% include general/footer.html %}     	| app/_data/[lang]/general/footer.yml     	|

## Index

| Include                                    	| Data file                                                                  	|
|--------------------------------------------	|----------------------------------------------------------------------------	|
| {% include index/hero.html %}              	| app/_data/[lang]/index/hero.yml                                            	|
| {% include index/about.html %}             	| app/_data/[lang]/index/about.yml                                           	|
| {% include index/statistic.html %}         	| app/_data/[lang]/index/statistics.yml                                      	|
| {% include index/latest-news.html %}       	| app/_data/[lang]/index/latest-news.yml                                     	|
| {% include index/rockstar-speakers.html %} 	| app/_data/[lang]/index/rockstar-speakers.yml                               	|
| {% include index/location-map.html %}      	| app/_data/[lang]/index/location-map.yml                                    	|
| {% include index/venue.html %}             	| app/_data/[lang]/index/venue.yml                                           	|
| {% include index/twitter-feed.html %}      	| app/_data/[lang]/index/twitter-feed.yml                                    	|
| {% include index/partners.html %}          	| app/_data/[lang]/index/organizers.yml, app/_data/[lang]/index/partners.yml 	|
| {% include index/subscribe.html %}         	| app/_data/[lang]/index/subscribe.yml                                       	|
| {% include index/tickets.html %}           	| app/_data/[lang]/index/tickets.yml                                         	|
| {% include index/tickets-2.html %}         	| app/_data/en/index/tickets.yml                                             	|

## Blog

| Include                                	| Data file                        	|
|----------------------------------------	|----------------------------------	|
| {% include general/top-section.html %} 	| Fetchs data from pages            	|
| {% include blog/blog.html %}           	| app/_data/[lang]/blog/blog.yml 	|

## Schedule

| Include                                	| Data file                              	|
|----------------------------------------	|----------------------------------------	|
| {% include general/top-section.html %} 	| Fetchs data from pages                 	|
| {% include schedule/schedule.html %}   	| app/_data/[lang]/schedule/schedule.yml 	|

## Speakers

| Include                                     	| Data file                              	|
|---------------------------------------------	|----------------------------------------	|
| {% include general/top-section.html %}      	| Fetchs data from pages                 	|
| {% include speakers/speakers-list.html %}   	| app/_data/[lang]/speakers/speakers.yml 	|
| {% include speakers/speakers-list-2.html %} 	| app/_data/[lang]/speakers/speakers.yml 	|

## Team

| Include                                	| Data file                      	|
|----------------------------------------	|--------------------------------	|
| {% include general/top-section.html %} 	| Fetchs data from pages         	|
| {% include blog/blog.html %}           	| app/_data/[lang]/blog/blog.yml 	|

## Logistics

| Include                                        	| Data file                                        	|
|------------------------------------------------	|--------------------------------------------------	|
| {% include general/top-section.html %}         	| Fetchs data from pages                           	|
| {% include logistics/find-way.html %}          	| app/_data/[lang]/logistics/find-way.yml          	|
| {% include logistics/direction-details.html %} 	| app/_data/[lang]/logistics/direction-details.yml 	|

## Hackathon

| Include                                	| Data file                                                                  	|
|----------------------------------------	|----------------------------------------------------------------------------	|
| {% include general/top-section.html %} 	| Fetchs data from pages                                                     	|
| {% include hackathon/about.html %}     	| app/_data/[lang]/hackathon/about.yml                                       	|
| {% include hackathon/judges.html %}    	| app/_data/[lang]/hackathon/judges.yml                                      	|
| {% include hackathon/prizes.html %}    	| app/_data/[lang]/hackathon/prizes.yml                                      	|
| {% include hackathon/location.html %}  	| app/_data/[lang]/hackathon/location.yml                                    	|
| {% include index/partners.html %}      	| app/_data/[lang]/index/organizers.yml, app/_data/[lang]/index/partners.yml 	|