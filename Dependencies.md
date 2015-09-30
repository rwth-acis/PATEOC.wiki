# Resolving Dependencies -

### External JARs - 
* The project utilizes several external libraries to expedite smaller tasks such Algebra calculations, Rest APIs, Visualization, etc. 
* The pre-compiles JAR files for these libraries are included in the \lib folder.
All these JAR files need to be added to the project class path for the project to build.


### REST-OCD Web-Service

This project utilizes [REST-OCD-WEBSERVICE](https://github.com/rwth-acis/REST-OCD-Services) for detecting overlapping communities and extracting its covers. Hence it is the only dependency and needs to be resolved before building the project. 

It is recommended to download the REST-OCD-WEBSERVICE and run it locally. The complete step-by-step process for this has been described in its build section.
Kindly follow the [Build Process](https://github.com/rwth-acis/REST-OCD-Services/wiki/Build%20Process) of the WebService for further details.

Its associated [wiki](https://github.com/rwth-acis/REST-OCD-Services/wiki) comprehensively covers the steps to have the WebService up and running.

For any information on these please refer to [LAS2PEER](https://github.com/rwth-acis/LAS2peer-Template-Project
) project which it is a part off.

Additionally, the project also requires a set of external JARs for final build process. Follow [Build-Process](https://github.com/rwth-acis/PATEOC/wiki/Build-Process) for more details.

### Alternate -


Although there is an alternate way which skips the use of REST-OCD-WEBSERVICE for running the project. Intuitively, external OCD algorithm can be used on the graphs eventually both the graphs and its generated covers can be provided as input for the framework. See section [Alternate Running Process](https://github.com/rwth-acis/PATEOC/wiki/Alternate-Run-Process)