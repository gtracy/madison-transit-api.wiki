This documents how to reset the transit data in the API. It requires the system to crawl the Metro site to learn the layout and determine the endpoints that describe the real-time data. 

Wether you are creating a new server instance on App Engine for this project or are resetting the system when the Madison Metro releases their schedule changes, you'll need to follow this script.

_**Notes:**_
SMB = SMSMyBus
GTFS = Google Transportation File Specification

## Flush the datastore for existing data
For existing applications, use the App Engine Datastore Admin panel to delete the following Entities:
* StopLocation
* StopLocationLoader
* RouteListing
* DestinationListing

## Import the Metro's stop details
Import the GTFS data that describes the Metro system. The only piece we use in this process is the stops data.

* The GTFS data can be found on the GTFS exchange. Usually faster than asking the Metro:
            http://www.gtfs-data-exchange.com/agency/metro-transit-city-of-madison/

* Using App Engine’s bulk uploader, import the GTFS data 
	    https://developers.google.com/appengine/docs/python/tools/uploadingdata

### Run the bulkloader
The import is a bit of a hack. There’s likely a way to do this in one step using the bulkloader, but the SMB code is doing it in two steps.

Enable the bulkloader interface to load the GTFS data into a temporary data model - StopLocationLoader. By default, the interface is disabled. The configuration is found in the builtins section of app.yaml.

`- remote_api: on`

Run the loader from the command line of your development environment (scroll to the right)

    appcfg.py upload_data --config_file=bulkloader.yaml --filename=mmt_gtfs/stops.txt --kind=StopLocationLoader --url=http://<version>.<appid>.appspot.com/_ah/remote_api

Note that if you're running the bulkloader on a local instance of the app, enter any email and no password when prompted to authenticate.

### Transform the imported GTFS data
In a browser, hit the import endpoint to initiate the transformation of the temporary data model. The transformation spawns tasks for each stop. You’ll have to monitor the taskqueue to determine when the migration is complete

`http://<version>.<appid>.appspot.com/gtfs/port/stops`

The stops data is the only GTFS data that is imported. After importing and transforming the stops data, you can move onto the brute force crawling of the system.

## Crawl the Metro site for route details
Crawl the Metro system and store the web pages for real-time arrival estimates

The crawling digs into the live data to build a collection of RouteListing models. The route listings are the core data structure which enables the API to find the real-time data. It maps a route and stop to a URL on the Metro site which reports the arrival data.

_**Notes:**_
* Admin access to the application is required to start the crawler
* The crawler can only crawl the routes that are live. This means you have to run the crawler several times - weekdays, weekends, holidays and during the rush hour period

### Start the crawler
You can start the crawler via the browser (with admin access on the App Engine app)

`http://<version>.<appid>.appspot.com/crawl/routelist/configure/`

The crawler leverages the taskqueue to create several background jobs to complete the work. You will need to monitor the crawl queue via the App Engine dashboard to determine when it is complete.

_**Known Issues:**_
For reasons that were never debugged... there are a couple of DestinationListing entities that do not get initialized correctly during the craw. This results in missing labels when populating results for some stops within the API itself.

To combat this (until someone finds the root cause), you can manually populate the datastore.
* Direction 126 (ie Route 11) : name=UW-Dutch P&R id=126 label=UW-Dutch P&R
* Direction 103 (ie Route 12) : name=CapSq-Dutch P&R id=103 label=CapSq-Dutch P&R 
* Direction 154 (ie Route 25) : name=CapSq/E Towne id=154 label=CapSq/E Towne

## Flush the application's memcache
Using the App Engine dashboard, flush the memcache. The flush option can be found on the "Memcache Viewer" page.

## Create a developer key
If this is a *brand new* instance, you need to create a dummy key for the DeveloperKeys collection. 

`http://<version>.<appid>.appspot.com/crawl/routelist/configure/`

## Validation
There aren't any unit tests, but it's easy to verify any stop in the system by making APIs calls via the browser. 