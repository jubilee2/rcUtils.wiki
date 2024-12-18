## Overview
logDetailsParseDQ is an R function designed to parse data query log details into a structured format. It efficiently extracts key-value pairs, returning a list for further analysis.
## Syntax
```R
logDetailsParseDQ(details)
```
## Arguments
### details
A character vector containing data query log details.
### Return Value
A list of parsed log details.
## Examples
### Simple Data Query
```R
log_details <- "Open data query (Record: 1, Event: \"Event 1\")"
result <- logDetailsParseDQ(log_details)
```
Output:
```R
$Action
[1] "Open data query"

$Record
[1] "1"

$Event
[1] "Event 1"
```
### Multiple Data Queries
```R
log_details <- c(
  "Open data query (Record: 1, Event: \"Event 1\")",
  "Respond to data query (Record: 2, Event: \"Event 2\")"
)
result <- logDetailsParseDQ(log_details)
```
Output:
```R
[[1]]
$Action
[1] "Open data query"

$Record
[1] "1"

$Event
[1] "Event 1"

[[2]]
$Action
[1] "Respond to data query"

$Record
[1] "2"

$Event
[1] "Event 2"
```
### Edge Case - Quoted Value
```R
log_details <- "Open data query (Record: 1, Event: Event 1, Comment: \"with comma\")"
result <- logDetailsParseDQ(log_details)
```
Output:
```R
$Action
[1] "Open data query"

$Record
[1] "1"

$Event
[1] "Event 1"

$Comment
[1] "with comma"
```
## Notes
logDetailsParseDQ handles multiple data query log details.
Returns an empty list for invalid log details.
## Related Functions
logDetailsParseRecord: Extracts key-value pairs from log details.
logDetailsParseRecordInstance: Extracts instance numbers from log details.
logFilter: Filters log actions based on specified types.