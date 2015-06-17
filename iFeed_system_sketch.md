# iFeed system sketch

A description of the different parts of the system sketch below will be added later.

![](overwiew.png)

## Liferay-Portlet (portlet)
(portlet - the name of the module inside the code, minus prefixing 'iFeed-'). This system is a GUI for ifeed-administrators, creators and editors of the feeds themselves. It acquires data from LDAP-databases to get information about organizations and users to have as search arguments when accessing the Solr index. 
Terminology from the Apelon server is fetched according to a schema-time interval. This is stored inside the db, besides the data that the feeds consists of. 

## Integration Service (intsvc)
Gets search hits from the solr-server by converting the feeds to solr-syntax-queries and then providing the answer as Atom/Rss, Json/Jsonp. 

## Web-display (web)
Is a basic view of the solr-result for a feed.

## Web-Script (web-script)
A JavaScript that clients can use to load xsite, Ajax lists to display on their pages.