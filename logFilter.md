## Overview
logFilter is an R function designed to filter log actions based on specified types.
## Syntax
```R
logFilter(actions, types = c())
```
## Arguments
### actions
A character vector containing log actions.
### types
A character vector of types to filter by (or 'all' for all types).
## Return Value
A logical vector indicating whether each action matches the specified types.
## Examples
### Single Type
```R
actions <- c("Manage/Design", "Data export", "Create record")
types <- "manage"
result <- logFilter(actions, types)
```
Output:
```R
[1]  TRUE FALSE FALSE
```
### Multiple Types
```R
actions <- c("Manage/Design", "Data export", "Create record")
types <- c("manage", "record")
result <- logFilter(actions, types)
```
Output:
```R
[1]  TRUE FALSE  TRUE
```
### All Types
```R
actions <- c("Manage/Design", "Data export", "Create record")
types <- "all"
result <- logFilter(actions, types)
```
Output:
```R
[1] TRUE TRUE TRUE
```
## Notes
* logFilter handles NA actions correctly.
* Returns FALSE for actions without matching types.
