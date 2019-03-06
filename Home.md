# RDataWrangler
This packahge intends to provide simple common framework to emulate relational data base in R, and used either csv (comma separated) or excel as input data.
The main wrangler process function transforms source data frame and checks constraint using either standards function (as.character, as.Date) and custom function existing in the global environement (uniqueness, positive).
## General Information
### Version
**version 0.1** : development was based on scripts and algorithms using for data transformation process. It contains :
- parameter empty generation files 
- wrangler process with wrangler description consistency checking, both primary key (single & composed) and foreign key checking with custom management
- useful function to check field constraint (as positive, uniqueness, etc.)
This is a beta version tested on small artefactual data set [train data set](https://github.com/melissachamary/RDataWrangler/tree/master/data-test/train-set)
### R Dependancies
- readxsl
- data.table
- lubridate
- stringr

