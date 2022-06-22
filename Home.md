Welcome to the com.castsoftware.uc.externalinterface wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License.

Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of Content
  [Introduction](#Introduction)  
  [In what situation should you install this extension?](#situation)  
  [AIP Console compatibility](#AIPcompatibility)  
  [Supported DBMS servers](#SupportedDBMS)  
  [Supported Technologies](#SupportedTechnologies)  
  [Configuration instructions](#Configuration)  
  [Analysis processing](#Analysis)  
  [Checks to be performed upon analysis](#Checks)  
  [What results can you expect?](#What)  
  [Known issues](#KnownIssues)  
  [Limitations and potential enhancements](#Limitations)  
  [Release Notes](#Release)  


<a name="Introduction"></a>
## Introduction
Architecture Checker Models can be used to get the list of external interface of an Application with External environment/applications. These reports can be used for Modernization use case. Packages across multiple technologies are available.

<a name="situation"></a>
## In what situation should you install this extension?
When you want to discover how your application interacts with other applications.  
Use this extension after analysis. You can use Console >> Architecture studio to generate the Excel reports/look at source code. If models results are finalized you can add it to Snapshot and publish to Imaging.

<a name="AIPcompatibility"></a>
## AIP Console compatibility
This extension has been tested with AIP Console 1.27.0 and AIP 8.3.39. It is compatible with any above releases.

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with CSS 3.0/4.0

<a name="SupportedTechnologies"></a>
## Supported Technologies
This extension brings Architecture Studio Models for the following technologies and library categories:   


|Category       | Java  | .Net  | Python  | HTML5  | AngularJS|
|---------------|-------|-------|---------|--------|----------|
| Web Services  |   X   |   X   |  X      | X      | X        |
| Data          |   X   |   X   |  X       |        |          |
| IO            |   X   |   X   |  X       |        |          |
| email         |   X   |   X   |         |        |          |
| Messaging     |   X   |   X   |         |        |          |
| Middleware    |   X   |       |         |        |          |
| Network       |   X   |   X   |         |        |          |
| Reporting     |   X   |   X   |         |        |          |
| Telnet        |   X   | TOBE  |         |        |          |
| others        |   X   |       |         |        |          |

<a name="Configuration"></a>
## Download, installation and configuration instructions
Follow the instructions available at https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP to download and install the extension. Unit test it at Console>>Architecture studio and if fine use it on Imaging by adding it to Snapshot.

<a name="Analysis"></a>
## Analysis processing
Analysis needs to be completed to use these models.

<a name="Checks"></a>
## Checks to be performed upon analysis
N/A

<a name="What"></a>
## What results can you expect?
Use the Consolidate*.CASTArchitect models and Service_Entries_Inventory_alltechno.CASTArchitect to get the results.<br />
1. Consolidate* Models <br />
  Select a specific application and run the models against them. Click on green Access link to see the results. End point to other Application are listed here wrt Webservices, Mails, Network[RMI/JNDI/LDAP/SSH], Reporting, IO ,Middleware, data [can be used if DB is not provided]
<img width="956" alt="Screenshot (32)" src="https://user-images.githubusercontent.com/93122168/169015240-0c8cdf46-af5c-4d6d-9d4c-93386ce90fa1.png">

2. Service_Entries_Inventory_alltechno <br />
 Select the link between front-end and call to Webservices - http/https End point to other Application are listed here    
 Select the link between Receive Webservices to Back-end - Entry point from other Application are listed here    
<img width="592" alt="Screenshot (37)" src="https://user-images.githubusercontent.com/93122168/169017487-d60f175e-fef8-40df-ae00-3b6408236696.png">
 
3. Detail Documentation<br />   
Present inside Description folder    
<img width="739" alt="Screenshot (39)" src="https://user-images.githubusercontent.com/93122168/169007467-f87bdaf1-7ae8-4297-aec3-09778b0f59c8.png">
 
<a name="KnownIssues"></a>
## Known issues

- None

<a name="Limitations"></a>
## Limitations and potential enhancements

- Increase the supported frameworks and libraries taken into account in the various models.   

<a name="Release"></a>
## Release Notes

## Version 1.0.0
* Initial publication

## Version 1.0.1
* Fixed the issue with Nuget Install where most of the folders are not installed  

## Version 1.0.2  
* Added some links in not like section of Java (webservices, IO, Network, Messaging) and .NET(Messaging and IO)   