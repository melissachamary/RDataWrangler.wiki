# Parameter files description

## Source file
Source file intends to describe table resources location, it should be on csv format, and composed to ad minimum two columns named tableName and sourcePath.

| tableName  | sourcePath  | 
|---|---|
|name of source table used : 1. to generate source table list and to describe transformations in wrangler parameter file    | table location   |

**Notice** to get new empty source file you can use the get_source_(directory_location)

## Wrangler parameters


|    Wrangler field          | description                            | explanation                                                                                                                   |
|--------------|----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **source_table**|     name of original resource table    |                                                                                                                               |
| **source_field** |       name of source_table column      |                      if target_field is composed by multiple source_field, please use **pipe** separator                      |
| **target_table** |        name of destination table       |                                                                                                                               |
| **target_field** |       name of target_table column      |                                     any function loaded in your global environment *nb:1*                                     |
| **mapper**   | tranformation function on source_field |                                     any function loaded in your global environment *nb:2*                                     |
| **check**  |       constraint on target_field       | three management options are available **flag** exception in new column, **delete** data in column and both (**delete_flag**) |
| **check_fail** |            check management            |                                                              ----                                                             |
| **ref_table** |            foreign key table           |                                                              ----                                                             |
|  **ref_field**|            foreign key field           |                                                              ----                                                             |
|  **ref_fail**   |    foreign key constraint management   | three management options are available **flag** exception in new column, **delete** data in column and both (**delete_flag**) |

#### Some usefull contraint transformation and management were added to the package 
*nb:1* : **positive**, **uniqueness**, **boolean**, **as.ID** ([see for more details](https://github.com/melissachamary/RDataWrangler/wiki/Tutorial-:-train-data-set#fill-wrangler-parameter-file))
*nb:2* : **generateKey** ([see for more details](https://github.com/melissachamary/RDataWrangler/wiki/Tutorial-:-train-data-set#fill-wrangler-parameter-file))