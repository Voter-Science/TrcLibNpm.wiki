TRC supports a basic expression language for applying filters. 

## Examples
* `City == 'Kirkland'` - select rows where the city is kirkland.
* `history > 35% && history < 0.5` - the history value is between 35% and 50%. 
* `IsFalse(XVoted) && IsTrue(XTargerPri)` - select rows where XVoted is false and XTargetPri is true. 
* `Party ==[4,5]` - the party value is in the set of [4,5]
* `Party !=[1,5]` - the party value is not 1 or 5. 

## terminals 

| Kind | Rule | Description | Example |
| --- | --- | --- | --- |
| Identifier | A-Za-z0-0_ | These map to column names.  | FirstName, Worker_Id |
| String | enclosed in single quotes |  string literal. | 'hello' |
| Number | (0-9)+ | can be be integer or decimal. If a number ends in %, it's converted to decimal (divide by 100). | 15; .12; 45% |
| Boolean | case-insensitive 'true' or 'false' | boolean value |  True, TRUE, true, False, FALSE |
| Sets |  | unordered set. May only appear on the RHS of an expression | [1,3] 

## Operators 

| Operator | Details | 
| --- | --- | 
| == | equals | 
| != | Not equals |
| < | Less than  |
| <= | Less than or equals |
| > | Greater than |
| > | Greater than or equals |
| && | Binary And.  | 
| \|\| | Binary Or | 

### Coercion and comparison rules

* String and identifier comparison is case insensitive 
* Strings may coerce. For example, `(3 == '3')` evaluates to true since the number 3 is converted to a string. 
* Booleans: IsTrue(), IsFalse(): The expressions are flexible on coercing values to booleans. 0, 0.0, blank, "False" all translate to False. IsFalse() is defined as !IsTrue() 

For Binary operations, you may need to use IsTrue/IsFalse/IsBlank/etc to coerce the arguments to boolean values. 


### Range
supports combining less than to form a range expression like: `.15 < b < 54` or `32 <= b <= 50`

`a < x < b` is semantically the same as `(a < x) && (x < b)`

### Set comparison
Semantics for set comparison: 
`x == [a,b,c]` is the same as `(x==a || x==b || x == c)`.

`x != [a,b,c]` is the same as `!(x == [a,b,c])`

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

### Common functions 
| Function | Description | Examples 
| --- | --- | --- |
| Concat(x1,x2,...) | concatenate strings together directly.  | Concat('a', 'b') == 'ab' |
| Concat2(x1,x2,...) | concatenate strings together, join with spaces  | Concat2('a',b') = 'a b' |
| IsBlank(x) | returns whether the value is whitespace. | IsBlank('') == true; IsBlank(0) == false. |
| IsTrue(x) | returns if x coerces to true |
| IsFalse(x) | returns if x coerces to false |
| Age(x) | returns age in years. If x is an int, returns as is. IF x is a dateTime, return (now-x).TotalYears. |  Age(12) == 12; Age('6/1/2015') == 3 | 


### Advanced 
| Function | Description | Examples 
| --- | --- | --- |
| Norm(x) | Normalize a string.  | | 
| Hash(x) | returns a deterministic one-way hash of x | |