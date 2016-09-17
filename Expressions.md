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
