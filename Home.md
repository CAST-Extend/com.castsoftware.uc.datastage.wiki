Welcome to the com.castsoftware.uc.datastage wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for **IBM DataStage**, aka **IBM WebSphere DataStage**, aka **IBM InfoSphere DataStage**.

<a name="situation"></a>
# In what situation should you install this extension?
The Extension should be used in the following situations:
AI Admins who need to analyze applications which use IBM InfoSphere DataStage ETL tool. This is IBM Information Platforms Solutions suite. It uses a graphical notation to construct data integration solutions and is available in various versions such as the Server Edition, the Enterprise Edition, and the MVS Edition. If your application contains IBM InfoSphere DataStage ETL source code and you want to view these object types and their links with other objects, then you should install this extension.

Use Cases of Extension:
- Function Point Counting
- Knowledge Discovery

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.
It relies on UA and extension SDK.    
Furthermore, it has been tested with:    
- CAST AIP 8.3.50  

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions

Add analysis unit for DataStage language.

<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions

The following points indicate how to extract source code, give instructions for source code delivery, all elements that are to be given to a technology Subject Matter Expert who has access and authorizations to source code repositories:
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

|Source Code Type   | Required Extension |  Mandatory/Optional | Comments   |
| ------------- | ----------------- |  ------------------ | -------------   |
| Datastage  | *.dsx   | Mandatory   | DataStage repository export. Please note the XML export (extension .xml) is NOT accepted by this extension |



<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio using a User Defined UA Job by Selecting Datastage from the language list.

<a name="checks"></a>

## Checks to be performed upon analysis

dsxcast file created in the deploy path. 
<a name="expect"></a>
# What results can you expect?

Once the analysis/snapshot generation has completed. The following objects, links will be available in CAST Enlighten/TCC.
After analysis, you should get the list of all object types in module section. The following objects will be displayed in CAST Enlighten.

* DataStage CHashed FileStage
* DataStage CTransformer Stage
* DataStage CTrx Output
* DataStage CHashed Input
* DataStage CHashed Output
* DataStage CTrx Input
* DataStage CCustom Stage
* DataStage CSeqFile Stage
* DataStage CSeq Input
* DataStage CRoutine
* DataStage CCustom Output
* DataStage CCustom Input
* DataStage CODBC Stage
* DataStage CJob Defn
* DataStage CODBC Output
* DataStage CAnnotation
* DataStage STAGETYPE
* DataStage User Table
* DataStage Code Section
* DataStage ROUTINE
* DataStage FUNCTION
* DataStage Target TABLE
* DataStage CContainer View
* DataStage DB File OPS
* DataStage File Access
* DataStage JOB
* Unknown DataStage JOB

This translates to the following in CAST Enlighten:

<a name="links"></a>

NA


<a name="graphical"></a>
# Sample graphical view in Enlighten
![UnknownDatastagejob](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.datastage/main/unknowndatastagejob.JPG) 
![datastagetocobolcopybook](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.datastage/main/jcltodatastage.JPG)
![datastagetodatabase](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.datastage/main/datastage_database.JPG)

<a name="rules"></a>
# List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast User Community.
## Version 1.0.1 Release Notes
* Refined many patterns, created new objects and made it working!

## Version 1.3.3 Release Notes
* Updated to make it compatible with AIP Console

## Version 1.3.4 Release Notes
* fixed issue with deploy folder

## Version 1.3.7 Release Notes
* JCL to datastage is supported.
* Datastage to cobol is supported.
* Datastage to Database is supported.

## Version 1.3.8 Release Notes
updated preprocessor