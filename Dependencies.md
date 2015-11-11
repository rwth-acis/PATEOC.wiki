
* There exists no external dependencies for running the framework as all the algorithms have been locally implemented. Refer [wiki](https://github.com/rwth-acis/PATEOC/wiki/Build-Process) for building and resolving compilation errors.
* One of the main component of the framework is the overlapping community detection module
* To maintain usability, the internally available [REST-OCD-WEBSERVICE](https://github.com/rwth-acis/REST-OCD-Services) has been integrated as an alternative community detection. 
* The OCD-WEBSERVICE was locally developed at the RWTH Aachen i5 Chair.
* Further details of building and starting the Web-Service is described below.


**REST-OCD Web-Service**

* [REST-OCD-WEBSERVICE](https://github.com/rwth-acis/REST-OCD-Services) is a service hosted in the LAS2Peer system for detecting overlapping communities and extracting its covers. 

* It is recommended to download the REST-OCD-WEBSERVICE and run it locally. The complete step-by-step process for this has been described in its build section.
* Its associated [wiki](https://github.com/rwth-acis/REST-OCD-Services/wiki) comprehensively covers the steps to have the WebService up and running.
* The complete guide on building and running the service is described in the build section of the wiki- [Build Process](https://github.com/rwth-acis/REST-OCD-Services/wiki/Build%20Process).

* For any information on these please refer to [LAS2PEER](https://github.com/rwth-acis/LAS2peer-Template-Project
) project which it is a part off.


**Alternate**
* An alternate to using the OCD-WEBSERVICE is using any other OCD algorithms desired given a simple wrapper is written and used to read the covers into the framework.
* One such algorithm that was extended is the [AFOCS](https://www.cise.ufl.edu/research/OptimaNetSci/tools/nsa_source.html) Algorithm. The wrapper is already included in the framework.
* Intuitively, both the graphs and its covers generated from the external algorithm is provided as input for the framework. See section [Running Process](https://github.com/rwth-acis/PATEOC/wiki/Run-Process)