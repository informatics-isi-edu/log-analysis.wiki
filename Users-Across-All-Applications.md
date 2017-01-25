# Legend
|                        |                                                                                        |
|------------------------|---------------------------------------------------------------------------------------:|
|   **Distinct Users:**   | Entries where in User JSON was captured (Essentially needs log in to access the host) |
| **Distinct Anonymous Ips:** |Entries where User JSON was not captured and hence substituting the IP address     |

# Users across all Applications
|Period|Days|Distinct Users|Distinct Anonymous Ips|
|------|:--:|:------------:|--------------------:|
|2016-04-27 to 2016-12-19 |236|85|1199|

## Distribution of the above values
[Download Excel File](https://github.com/informatics-isi-edu/log-analysis/blob/master/Excel-Analysis/Raw%20Email%20List.xlsx?raw=true) with individual user entry

| Host Name                       | Period                   | Days | Distinct Users | Distinct Anonymous Ips |
|---------------------------------|--------------------------|------|----------------|------------------------|
| _data.gpcrconsortium.org_       | 2016-05-27 to 2016-12-19 | 206  | 40             | 49                     |
| _facebase-www.isrd.isi.edu_     | 2016-10-17 to 2016-12-19 | 63   | 20             | 605                    |
| _staging.gpcrconsortium.org_    | 2016-05-24 to 2016-12-08 | 198  | 16             | 0                      |
| _www.rebuildingakidney.org_     | 2016-05-10 to 2016-12-19 | 223  | 9              | 177                    |
| _dev.gpcrconsortium.org_        | 2016-05-31 to 2016-12-19 | 202  | 6              | 101                    |
| _synapse.isrd.isi.edu_          | 2016-08-24 to 2016-12-19 | 117  | 5              | 0                      |
| _cirm.isrd.isi.edu_             | 2016-09-22 to 2016-12-15 | 84   | 4              | 0                      |
| _staging.rebuildingakidney.org_ | 2016-06-06 to 2016-12-13 | 118  | 3              | 62                     |
| _gpcr-expt01.misd.isi.edu_      | 2016-11-01 to 2016-11-06 | 5    | 3              | 30                     |
| _cirm-staging.isrd.isi.edu_     | 2016-08-18 to 2016-12-14 | 190  | 3              | 0                      |
| _dev.rebuildingakidney.org_     | 2016-08-12 to 2016-12-19 | 49   | 2              | 162                    |
| _demo1.gpcrconsortium.org_      | 2016-10-31 to 2016-12-19 | 129  | 2              | 15                     |
| _synapse-dev.isrd.isi.edu_      | 2016-05-16 to 2016-06-23 | 38   | 2              | 0                      |
| _synapse-staging.isrd.isi.edu_  | 2016-08-12 to 2016-12-13 | 123  | 2              | 0                      |
| _dev.facebase.org_              | 2016-07-20 to 2016-12-19 | 25   | 1              | 129                    |
| _demo2.gpcrconsortium.org_      | 2016-11-06 to 2016-12-01 | 152  | 1              | 21                     |
| _dev.isrd.isi.edu_              | 2016-04-27 to 2016-12-19 | 23   | 0              | 302                    |
| _staging.facebase.org_          | 2016-08-14 to 2016-12-16 | 236  | 0              | 21                     |
| _mcdb-dev.isrd.isi.edu_         | 2016-10-19 to 2016-12-16 | 58   | 0              | 13                     |
| _demo.facebase.org_             | 2016-09-07 to 2016-09-30 | 124  | 0              | 11                     |


_**Note:**_ Distinct User Count in the above table will not match with that of Users across all Applications as some users might be present on various applications