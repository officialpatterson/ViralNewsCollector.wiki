Welcome to the ViralNewsCollector wiki!

The application periodically crawls popular sites for 'viral' articles or articles which may discuss content found on Twitter.

There are 6 sources:
* Google News (where query is viral)
* Mashable's Twitter section
* BuzzFeed's Buzz Section
* Viral Hours
* UniLad
* The Lad Bible

Relevant links found on each source are retrieved and saved to a couchDB instance, along with the URL, title, and timestamp of retrieval.

Each source is crawled every 30 minutes. This means that each article should be fresh enough for its intended use and the sites do not get hammered by the application. Also, many sources actually contain the time of publishing.