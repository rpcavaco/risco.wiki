
# RISCO Wiki

This is the hub repository for **RISCO Web Maps (V2[1])** client libraries and server software.

**RISCO Web Maps** is a generic browser-based 2D GIS data visualisation and editing solution oriented for responsiveness and mobile support.

## What is RISCO

- is a tightly coupled server  + client solution
- communication between server and client is based on a compressed GeoJSON - like protocol (looking for implementing it in upcoming JSON-FG standard)
- allows for the publishing of PostGIS tables, enabled by merely filling an entry in a metadata table 
- work is being done to make it a comfortable graphic editing environment
- RISCO is being added a collection of widgets
- RISCO is also being added some dashboarding items

## Why RISCO

Central objective of creating RISCO: provide direct read and write web access to PostGIS tables.

Publishing web maps on wide available JS API's like [Leaflet](https://leafletjs.com/) or [OpenLayers](https://openlayers.org/) is a client-side only out-of-the-box solution to straightaway display GIS data.

After having your web map published like that, you might stumble into some difficulties:
- usually you will rely on some third party WFS or WMS layers provider infrastructure for which you have limited or no admin access and you cannot easily adapt or customise it to your needs;
- widgeting: you will be wondering for out-of-the-box functionality beyond feature popups like, e.g., *table of contents*, base map swapping, measuring tools, etc.;
- you might need to edit data and you might want to do it fully real-time, either on desktop or on mobile, having edits reflected on published maps without delay - existing libraries do provide base functionality for this but you must know how to, and put some effort to, properly wire it to an available geo web services provider infrastructure.

RISCO tries to address these needs, providing basic out-of-the-box client-side functionality combined with rich server side functionality and a tight coupling between both, client and server sides of your solution.

RISCO was devised to work at larger scales, for municpalities or regions, providing a reliable editing environment. For this, RISCO is prepared to use cartesian coordinates used on larger scale cartography. For many reasons, usual  Web Mercator EPSG:3857 coordinate system should be avoided. 

## Getting Started

### PostGIS Geodatabase backend

RISCO requires PostGIS. RISCO features server [rpcavaco/riscosrv_v2](rpcavaco/riscosrv_v2), is not compatible with any other geodatabase backend.

RISCO client can consume other [data sources](rpcavaco/riscojs_v2?tab=readme-ov-file#currently-supported-datasources).

#### Preparing the geodatabase backend

Please first check the RISCO PostGIS deployment [repository](rpcavaco/riscosrv_v2_pg). 

As you can see, there you'll find a [deployment scriot](rpcavaco/riscosrv_v2_pg/for_deployment/risco_pg_deployment.sql).

Before running, in order to prepare your database structure for RISCO, please read and follow necessary steps described in the [installation](rpcavaco/riscosrv_v2_pg?tab=readme-ov-file#installation) section.

Be specially aware of preparations for defining and creating the RISCO's schema owner user.

> [!CAUTION]  
> **risco_request** and **risco_request_geometry** tables are unlogged in order to offer lowest insert and select times. Specially risco_requst_geometry tends to have a VERY fast growth rate, possibly hitting MILLIONS of records in a typical use day. DON'T FORGET to provide a cleaning routine for both tables.

#### Configuring the backend to serve PostGIS tables

Please follow steps outlined in this (link TBD) section.

-----

**Notes**

[1]: V2 stands for "Version 2": current RISCO evolved from a much more limited preceding package.
