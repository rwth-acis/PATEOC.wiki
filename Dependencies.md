


# Resolving Dependencies -

### External JARs - 
* The framework utilizes several external libraries to expedite smaller tasks such Algebra calculations, Rest APIs, Visualization, etc. 
* The pre-compiles JAR files for these libraries are included in the \lib folder.
All these JAR files need to be added to the project class path for the project to build.


### Overlapping Community Detection Service - 
* One of the main component of the framework is the community detection module for which the [REST-OCD-WEBSERVICE](https://github.com/rwth-acis/REST-OCD-Services) is utilized. 
* Further details of building and starting the Web-Service is described below.

**REST-OCD Web-Service**

* [REST-OCD-WEBSERVICE](https://github.com/rwth-acis/REST-OCD-Services) is a service hosted in the LAS2Peer system for detecting overlapping communities and extracting its covers. 

* It is recommended to download the REST-OCD-WEBSERVICE and run it locally. The complete step-by-step process for this has been described in its build section.
* Its associated [wiki](https://github.com/rwth-acis/REST-OCD-Services/wiki) comprehensively covers the steps to have the WebService up and running.
* The complete guide on building and running the service is described in the build section of the wiki- [Build Process](https://github.com/rwth-acis/REST-OCD-Services/wiki/Build%20Process).

* For any information on these please refer to [LAS2PEER](https://github.com/rwth-acis/LAS2peer-Template-Project
) project which it is a part off.


**Alternate**

Although there is an alternate way which skips the use of REST-OCD-WEBSERVICE for running the project. Intuitively, external OCD algorithm can be used on the graphs eventually both the graphs and its generated covers can be provided as input for the framework. See section [Alternate Running Process](https://github.com/rwth-acis/PATEOC/wiki/Alternate-Run-Process)