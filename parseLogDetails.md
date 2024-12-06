## Overview
`parseLogDetails` is an R function designed to extract key-value pairs from log details. It efficiently parses log data, returning a list of key-value pairs for further analysis.
## Syntax
```R
parseLogDetails(details)
```
## Arguments
### details 
A character vector containing log details.
## Return Value
A list of key-value pairs parsed from the log details.
## Examples
### Simple Key-Value Pairs
```R
log_details <- "name = 'John', age = '30'"
result <- parseLogDetails(log_details)
```
Output:
```R
$name
[1] "John"

$age
[1] "30"
```
### Checkbox Key-Value Pairs
```R
log_details <- "hobbies(1) = checked, hobbies(2) = unchecked"
result <- parseLogDetails(log_details)
```
Output:
```R
$hobbies___1
[1] "1"

$hobbies___2
[1] "0"
```
### Mixed Key-Value Pairs
```R
log_details <- "name = 'Jane', hobbies(1) = checked, age = '25', hobbies(2) = unchecked"
result <- parseLogDetails(log_details)
```
Output:
```R
$name
[1] "Jane"

$hobbies___1
[1] "1"

$age
[1] "25"

$hobbies___2
[1] "0"
```
## Notes
`parseLogDetails` handles multiple log details with and without instance numbers.
Returns an empty list for log details without key-value pairs.
## Related Functions
parseLogDetailsToInstance: Extracts instance numbers from log details.
