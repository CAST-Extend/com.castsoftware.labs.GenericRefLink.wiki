Welcome to the com.castsoftware.labs.GenericRefLink wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Introduction
This extension adds support for **Generic Regex Link to CAST Object** .
It manages the following aspects:
* Create links to Cast objects as per the Regex search and file extension specification in the XML config file:
  
* sample **generic.xml** XML Specification or config file
  -   

   
*	RegexPatternBefore - RegexPatternAfter	- Any Pattern before/after or can be blank.

*	RegexPattern--Reg pattern cannot be null or blank  Note: pattern is enough additional start/end quote “ ‘ is not required.

*	RefFileExtension--Search source file extension example .JSP or .JAVA or .CSHARP.

*	RefFileCastCatergory--	Example jsp   CAST_Web_All_Files Java -JV File .

*	TargetObjectCategory--	Example: JV_METHOD Type.

*	TargetObjectname--	name.

*	LinkType	--Link type calllink.

*	LinkOrginRef---	True – arrow link direction from ref to object / False – arrow link Cast object to ref file.

Note : 
*	No limit to search (copy xml search node set appropriate values) .
*	Multiple  regex pattern on same file is allowed (copy search node set) .

# In what situation should you install this extension?
When your  application links are missing, have a Regex pattern and you want to compute transactions.

## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

# File extension  compatibility

This extension is compatible with any file extension in Cast tables :

| File Extension version   | Supported | Comment |
| -----------------------------|:---------:|:--------|



# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.2.7, 8.3.0 and will be also in future versions.
It relies on Extension SDK API, and comes with its own AIP upgrade (backward compatible)

# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/check.png)  |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)   |    ![Not Supported](https://github.com/CAST-Extend/com.castsoftware.uc.peoplesoft.security/blob/master/error.png)    | 

# Configuration instructions

Once registered (Manage Extension with Server Manager), this extension is integrated to the normal process of a JEE analysis.
In order to enable the Environment profile part of the extension, you need to perform the following steps:
* Edit Application
* Select Analysis tab
*
* Save settings


# Operation instructions

## Source preparation and analysis configuration instructions
none.       
the extension will work both at analysis level (during JEE analysis) as well as at application level (after all analyzers)


## Analysis processing

Analysis will be conducted as follow:       
* None
           
* The application level part will run on the specified source code, and it will process the file.
  * This task writes in the log file "ApplicationExtensions.castlog" from LISA folder. This log is important to check.   
     

## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Errors should be fixed.
  * Warning messages should be explained or fixed        
Following Warning message is harmless (and expected): you should ignore them         
> Warning	MODULMSG ; Job execution	<a message ...>         

* Check Analysis Unit content
  * Objects created will be reported in the log. The AU content will also reflect this.
    
Sample AU content:

<insert screen-shot of CMS AU content with specific object types created>


# What results can you expect?

Custom objects will be created in Analysis Service as follow:

## List of custom objects
|None|


## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| calllink        | <aType>         |  <aType>        |  <explain the criteria for link creation >                      |

## Sample graphical view in Enlighten

<Insert here a representative GV depicting the custom objects created and their links with specified methods>


## List of quality rules 

none


# Known issues

- none reported


# Limitations and potential enhancements

- add any if known enhancement


# Versions

## Version 1.1.0 Release Notes
*  First public version
General reference pattern from file to  Cast Object link using XML configuration specification file placing the regex reference pattern ,search file extension and cast object type need to be linked.


