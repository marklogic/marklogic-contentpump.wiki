This page is a Getting Started Guide for development of MLCP and Hadoop Connector with Eclipse.

- [Import into Eclipse](#import-into-eclipse)
- [Debug MLCP](#debug-mlcp)
- [Useful Plugins](#useful-plugins)
- [FAQ](#faq)

## Import into Eclipse
1\. Fork the project on GitHub and clone your copy.
```bash
$ git clone git@github.com:username/marklogic-contentpump
$ cd marklogic-contentpump
$ git remote add upstream git://github.com/marklogic/marklogic-contentpump.git
```  
2\. Open Eclipse and install necessary [plugins](#useful-plugins).  
3\. File -> Import -> Maven -> Existing Maven Projects -> Root Directory -> Browse -> Choose root directory of the project  
4\. Select all projects -> Finish. You might see a dependency error in MLCP pom.xml because MLCP has a dependency on Hadoop Connector (mapreduce directory), and Hadoop Connector hasn't been built  
5\. Right click *marklogic-contentpump* project (parent project of MLCP and Hadoop Connector) -> Run As -> Maven Build  
6\. Type "package" in **Goals**, and select **Skip Tests**. Then click **Run**  
7. After it's successfull built, the MLCP dependency issue should be resolved. If not, close the MLCP project and reopen will help.

## Debug MLCP

You can always use the regular and recommended way, which is invoking mlcp.sh (or mlcp.bat on Windows), to run MLCP (and verify your changes). However, if you really want to use Eclipse to debug MLCP, these are some useful tips. 

### Configure logging

1\. Unzip the MLCP bin zip in the *deliverable* directory of MLCP after you have successfully built MLCP.  
2\. Right click [imported MLCP project]((#import-into-eclipse)) in Eclipse Package Explorer -> Build Path -> Configure Build Path  
3\. Select "Libraries" tab -> Click "Add External Class Folder" on the right -> Choose the "conf" directory under the unzipped folder  
4\. Click "Ok"

### Run MLCP Command

1\. In package Explorer, navigate to src/main/java -> com.marklogic.contentpump -> ContentPump.java  
2\. Right Click ContentPump.java -> Run As -> Java Application

MLCP can only be debugged in local mode (because running distributed mode means running in a different JVM on another machine)

## Useful Plugins
- Git Integration - [Git in Eclipse](https://eclipse.github.io/)
- Maven Integration - [M2Eclipse](http://www.eclipse.org/m2e/)

## FAQ

**Question** How to resolve error "Error Plugin execution not covered by lifecycle configuration"?  
**Answer** This is caused by Maven build phase binding in pom file. The easiest solution is to adopt the "quick fix" provided by Eclipse. See this [page](https://www.eclipse.org/m2e/documentation/m2e-execution-not-covered.html) for more information on this issue.