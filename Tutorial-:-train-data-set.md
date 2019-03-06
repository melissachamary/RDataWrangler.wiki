## create parameter files
*For more detail about parameter please referes to **parameter** wiki page *
Notice, if *folder_path* is empty for both function, only the corresponding R data frame will be generated
1. Source file 
`get_sources_file(folder = ...)` create empty source_data.csv in directory path
2. Wrangler file 
`get_wrangler_parameter_file(folder = ... )` create empty wrangler_parameter_file.csv in directory path

Notice, if *folder* argument is empty, only the corresponding R data frame will be generated

## fill wrangler parameter file 
### project specific function
#### mapping function
`generateKey` : generate indice identifier of unique data.table column subset
### check contraint function
`positive` : check vector of numeric contains only positive value
`boolean` : check vector is logical (na authorized)
`uniqueness` : check uniqueness of each value in vector
`as.ID` : key function that check uniqueness and identify primary key
###  rule to wrangler target table
1. Each target table should have one unique `as.ID` constrain column (error if not)
2. Each target table are created in same order that indicate in the wrangler file; constraint are checked during the creation. If one table (A) referes to another (B) (foreign key constraint); table B should be declared before table A.
