This documents how to reset the transit data in the API.

Wether you are creating a new server instance on App Engine for this project **_or are resetting the system when the Madison Metro releases their schedule changes_**, you'll need to follow this script.

_**Notes:**_
SMB = SMSMyBus

GTFS = Google Transportation File Specification

## Flush the datastore for existing data
For existing applications, use the App Engine Datastore Admin panel to delete the following Entities:
* StopLocation
* StopLocationLoader
* RouteListing
* RouteListingLoader
* DestinationListing

## Import the Metro's stop details
Import the GTFS data that describes the Metro system's stop and route data.

* The GTFS data can be found on the GTFS exchange. Usually faster than asking the Metro:
            http://www.gtfs-data-exchange.com/agency/metro-transit-city-of-madison/

* Metro is hand-crafting a route file that maps external routes, stops and destinations (what you would see in the actual schedule) to the internal IDs used by the Metro software system. This repo contains ```route-listing.csv``` which describes the routes. As is the case with the GTFS data, this file must be updated each time the Metro changes their schedule.

* The steps below automate the tools available with App Engine’s bulk uploader for importing the GTFS data.
	    https://developers.google.com/appengine/docs/python/tools/uploadingdata

### Run the bulkloader
The import is a bit of a hack. There’s likely a way to do this in one step using the bulkloader, but the SMB code is doing it in two steps.

Enable the bulkloader interface to load the GTFS data into a temporary data model - StopLocationLoader. By default, the interface is disabled. The configuration is found in the builtins section of app.yaml.

`- remote_api: on`

Run the loader from the command line of your development environment (scroll to the right)

    appcfg.py upload_data --oauth2 --config_file=bulkloader.yaml --filename=./stops.txt --kind=StopLocationLoader --url=http://<version>.<appid>.appspot.com/_ah/remote_api

    appcfg.py upload_data --oauth2 --config_file=bulkloader.yaml --filename=./route-listing.csv --kind=RouteListingLoader --url=http://<version>.<appid>.appspot.com/_ah/remote_api

Note that if you're running the bulkloader on a local instance of the app, enter any email and no password when prompted to authenticate.

### Transform the imported GTFS data
In a browser, hit the import endpoint to initiate the transformation of the temporary data model. The transformation spawns tasks for each stop and route. You’ll have to monitor the taskqueue to determine when the migration is complete

`http://<version>.<appid>.appspot.com/gtfs/port/stops`

`http://<version>.<appid>.appspot.com/gtfs/port/routes`

_*Order matters here. Transform the stops data first and wait for it to complete before transforming the route data*_. 

_**Notes:**_
* Admin access to the application is required to start the crawler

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

`http://<version>.<appid>.appspot.com/admin/api/create`

## Validation
There aren't any unit tests, but it's easy to verify any stop in the system by making APIs calls via the browser. 