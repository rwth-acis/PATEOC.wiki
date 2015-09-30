### Running the Framework

* All input to the framework is via the **Preferences.ini** file
* The datasets are input in the form of graph edgelists as a path to the file.


_Excerpt from Preferences.ini_
![](http://i.imgur.com/TmNDbTF.png)

* Algorithm - controls which algorithm should run

Given, there are 2 ways of running the framework (OCD-WEBSERVIVE or AFOCS) : the input paths are split as -
* DatasetName  = description. (optional)
* TotalTimesteps = number of files representing individual time snapshots. (mandatory)
* InputPath1.2 - representing graphs for Algorithm DMID/SLPA. (optional)
* InputPath3 - representing graphs for Algorithm AFOCS. (mandatory)
* CoverPath3 - if AFOCS is selected, the externally generated covers path is given here. (mandatory)