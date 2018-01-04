TRC supports a basic expression language for applying filters. 

## Examples
* `City == 'Kirkland'` - select rows where the city is kirkland.
* `history > 35% && history < 0.5` - the history value is between 35% and 50%. 
* `IsFalse(XVoted) && IsTrue(XTargerPri)` - select rows where XVoted is false and XTargetPri is true. 
* `Party ==[4,5]` - the party value is in the set of [4,5]
* `Party !=[1,5]` - the party value is not 1 or 5. 

## Rules

* identifiers map to columns.
* string literals are enclosed in single quotes
* numbers can be be integer or decimal. If a number ends in %, it's converted to decimal (divide by 100). 
* String comparison is case insensitive 
* Booleans: IsTrue(), IsFalse(): The expressions are flexible on coercing values to booleans. 0, 0.0, blank, "False" all translate to False. IsFalse() is defined as !IsTrue() 

## Operators 

| Operator | Details | 
| --- | --- | 
| == | equals | 
| != | Not equals |
| < | Less than  |
| <= | Less than or equals |
| > | Greater than |
| > | Greater than or equals |
| && | Binary And | 
| \|\| | Binary Or | 


## Functions

### Aggregators 

Aggregators can take an arbitrary number of scalar arguments 

| Function | Description | 
| --- | --- |
| Min(x1,x2,x3...) | returns the minimum value | 
| Max(x1,x2,x3...) | returns the minimum value | 
| Sum(x1,x2,x3...) | returns the sum of all values | 
| CountIf(x1,x2,x3...) | returns the number of items that coerce to a True value | 
| FirstNonBlank(x1,x2,x3...) | returns the first non-blank value | 
| MostCommon(x1,x2,x3...) | returns the most common value | 
| CountUnique(x1,x2,x3...) | returns the count of unique values  | 
| Average(x1,x2,x3...) | returns the arithmetic average | 

### 
| Function | Description | 
| --- | --- |
| Concat(x1,x2,...) | Concatate strings together  |
| Concat2(x1,x2,...) | Concatate strings together, join with spaces  |
| IsBlank(x) | returns whether the value is whitespace. IsBlank(0) == false.  |
| Concat | Concatate strings together  |
| IsTrue(x) | returns if x coerces to true |
| IsFalse(x) | returns if x coerces to false |
| Age(x) | returns age in years. If x is an int, returns as is. IF x is a dateTime, return (now-x).TotalYears. |
| Hash(x) | returns a one-way hash of x |

