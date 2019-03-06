# Parameter files description

## Source file
Source file intends to describe table resources location, it should be on csv format, and composed to ad minimum two columns named tableName and sourcePath.

| tableName  | sourcePath  | 
|---|---|
|name of source table used : 1. to generate source table list and to describe transformations in wrangler parameter file    | table location   |

**Notice** to get new empty source file you can use the get_source_(directory_location)

## Wrangler parameters
|             |           source_table          |                                     source_field                                    |        target_table       |                      target_field                     |                         mapper                        |                                                             check                                                             |    check_fail    |     ref_table     |     ref_field     |                                                            ref_fail                                                           |
|-------------|:-------------------------------:|:-----------------------------------------------------------------------------------:|:-------------------------:|:-----------------------------------------------------:|:-----------------------------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------:|:----------------:|:-----------------:|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------------:|
| description | name of original resource table |                             name of source_table column                             | name of destination table |              name of target_table column              |         tranformation function on source_field        |                                                   constraint on target_field                                                  | check management | foreign key table | foreign key field |                                               foreign key constraint management                                               |
| explanation |                                 | if target_field is composed by multiple source_field, please use **pipe** separator |                           | any function loaded in your global environment *nb:1* | any function loaded in your global environment *nb:2* | three management options are available **flag** exception in new column, **delete** data in column and both (**delete_flag**) |       ----       |        ----       |        ----       | three management options are available **flag** exception in new column, **delete** data in column and both (**delete_flag**) |