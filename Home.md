Welcome to the com.castsoftware.uc.externalinterface wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License.

Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of Content
  [Introduction](#Introduction)

  [In what situation should you install this extension?](#Inwhat)

  [AIP Console compatibility](#AIPConsole)

  [Supported DBMS servers](#Supported)

  [Configuration instructions](#Configuration)

  [Analysis processing](#Analysis)

  [Checks to be performed upon analysis](#Checks)

  [What results can you expect?](#What)

  [Known issues](#Known)

  [Limitations and potential enhancements](#Limitations)

  [Release Notes](#Release)



## Introduction
Architecture Checker are available which provide list of external interface of an Application with External environment/applications. These reports can be used for Modernization use case. Packages across multiple technologies are available.

## In what situation should you install this extension?
Use this extension after analysis. Use can use Console >> Architecture studio to generate the Excel reports/look at source code. If models results are finalized you can add it to Snapshot and publish to Imaging.

## AIP Console compatibility
This extension has been tested with AIP Console 1.27.x and above, and AIP 8.3.39 and above.

## Supported DBMS servers
This extension is compatible with CSS 3.0/4.0

## Download, installation and configuration instructions
Follow the instructions available at https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension. Unit test it at Console>>Architecture studio and if fine use it on Imaging by adding it to Snapshot.


## Analysis processing
Analysis needs to be completed to use these models.

## Checks to be performed upon analysis
NA

## What results can you expect?
Use the Consolidate*.CASTArchitect models and Service_Entries_Inventory_alltechno.CASTArchitect to get the results.<br />
1. Consolidate* Models <br />
  Select a specific application and run the models against them. Click on green Access link to see the results. End point to other Application are listed here wrt Webservices, Mails, Network- RMI/JNDI/LDAP/SSH, Reporting, IO-Input-output , data-can be used if DB is not provided etc
  ![Screenshot (32)](https://user-images.githubusercontent.com/93122168/168989573-d310905b-f7e8-40fb-bd91-750ae073e657.png) 
2. Service_Entries_Inventory_alltechno <br />
 Select the link between front-end and call to Webservices - http/https End point to other Application are listed here
 Select the link between Receive Webservices to Back-end - Entry point from other Application are listed here
![Screenshot (32)](https://user-images.githubusercontent.com/93122168/168989573-d310905b-f7e8-40fb-bd91-750ae073e657.png) 
3. Detailed Documentation<br />
Present inside Description folder
![Screenshot (32)](https://user-images.githubusercontent.com/93122168/168989573-d310905b-f7e8-40fb-bd91-750ae073e657.png) 
 
## Known issues
None

## Limitations and potential enhancements
None

## Release Notes
Version 1.0.0

 Initial publication

