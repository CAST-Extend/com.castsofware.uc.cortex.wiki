Welcome to the com.castsofware.uc.cortex wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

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
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension adds support for **Cortex scheduler** source code.  

<a name="situation"></a>
# In what situation should you install this extension?
When you have Cortex scheduler technology in the application    

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension is compatible with **all AIP versions 8.3.x**  


This extension is compatible with all AIP versions 8.3.x  
<a name="supporteddbms"></a>
# Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions
# Configuration instructions
Once registered, this extension is integrated into a manual process of a Universal Analysis.  
    
<a name="operation"></a>
# Operation instructions
Create in Console a UA job for Cortex technology        

<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
## List of custom objects
| ID          | Custom object type    | 
| ------------|----------------------|
| 2240006     | CortexPlanset|
| 2240007       | CortexJobset       |


<a name="links"></a>
## Links

## List of links between custom objects
| link type| Caller type     | Callee type     | Detection pattern (as of v1.1.0)    | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| useLink | Cortex Job set   |  JCL Job| useLink between Cortex job set and JCL job|
| useLink | Planset Job set   |  Cortex Job set| useLink between Planset job set and Cortex Job set|


Links between Cortex Jobs/Planset and JCL Jobs or JCL Procedures 
![CMS AU](https://raw.githubusercontent.com/CAST-Extend/com.castsofware.uc.cortex/refs/heads/main/Screenshot%202025-08-19%20154426.jpg)
![CMS AU](https://raw.githubusercontent.com/CAST-Extend/com.castsofware.uc.cortex/refs/heads/main/Screenshot%202025-08-19%20154517.jpg)


<a name="rules"></a>
## List of quality rules
N/A

<a name="knownIssues"></a>
# Known issues
None

<a name="limitations"></a>
<a name="rn"></a>
# Release Notes
## Version 1.0.0
* Initial version published
