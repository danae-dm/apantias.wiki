# 2.0.2
Start of Version Tracking in Wiki.
# 2.0.3 (not released)
Plan for this release is to provide an Event Tree and some tool to easily visualize data in a Jupyter Notebook
## 2.0.3b1
* Add automatic cpu and memory detection. If it cant be detected automatically it defaults to 8 CPUs and 16 GB RAM. It is no longer a parameter in the parameter file.
* virtual Datasets now use relative Paths. Data must be in the same folder as the .h5 file in a folder named "data". BUT: the preprocessing data is also added to an analysis file as a VDS, so if the path of the preprocessing data changes it wont show up anymore.
* added Event Tree