cXense Implementation

This document outlines the initial approach to implementing cXense DMP functions on TC Media properties 
and its broader network of partners. 

Initial Data Aquisition:
Configure 4 cXense Site Groups
- TCM Atlantic Canada: main entry point for all Atlantic Canada local newspapers.
The Telegram and The Guardian are the first sites to be deployed. 
- TCM Business: main entry point for all Business publications. 
Les Affaires has been deployed within this site group. 
- TCM Quebec:  main entry point for all Quebec local newspapers. 
l'Echo Abitibien and La Frontiere have been deployed within this group. 
- TCM Vertical: main entry point for all other TC owned properties. 
Publisac is partially deployed within this group  

The goal and intent is test the capabilities across the CMS platforms that we operate. Additionally 
the initial site selection focuses on linguistic capabilities across English and French and multiple 
knowledge domains. 

Observation: 

-Deployment and initial data collection is straight forward with no customization on our sites

--One exception to this is the Les Affaires site we dynamically create an element in the DOM to add 
a meta tag that cXense can recognize as an author. The usage of a container such as DTM or GTM 
facilitates this type of DOM manipulation. 

-The notion of groups and sub groups is supported in the JSON result from the /site/group endpoint 
but not readily available in the UI. 

-All Sites and Site Groups require support assistance to: 

--add the 'tcm' Customer Prefix - this is necessary for certain DMP and Insight functions. https://github.com/tcmedia-data/cxense/issues/1

--enable the DMP functions. 
https://github.com/tcmedia-data/cxense/issues/2


Discover method to deploy to 100+ sites across TC Network

--leverage python rest api - method proved with TC Partner Site Group - see below

--build json datastore with Site URL to cXense SiteGroupID and SiteID

Discover method to deploy to partner sites (LC Media only for now discuss on BRU/TRU)

--used as POC for the mass deploy. functional and simple methods. 

--Site Group: /site/group/create 

--Site: /site/create

Discover method to deploy to AMP and FIA implementations 
--AMP: https://wiki.cxense.com/display/cust/Accelerated+Mobile+Pages+%28AMP%29+integration
--FIA: https://wiki.cxense.com/display/cust/Facebook+Instant+Articles+%28FIA%29+Integration

Catalog Data Segments 

--currently in use on campaigns  [Core]

--in use on campaigns in the past 12 months [Core]

--remainder of segment library [Legacy]

Document  boolean logic from Core Audience Manager Segments 

Formulate cXense Segment Naming Convention 

Load Demographic Data into cXense

Ad Server Integration 

--DFP

--AppNexus

--DBM [requires cXense Technical staff]


Experimentation proves that the boolean logic can be extracted using the 