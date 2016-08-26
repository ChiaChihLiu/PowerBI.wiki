Welcome to the PowerBI wiki!


Rank
RANKX(all(source[Brand]),[Total Qty])

Rank by Brand
CALCULATE(RANKX(all(source[Brand]),[Total Qty]), source[Brand]="XXXX")

Qty by Brand
CALCULATE(sum(source[Volume]), source[Brand]="XXXX")

TOP 1
TOPN ( 1, ALL (source[Brand]), [Total Qty] )

Some cases need to be carefully:

IF(CALCULATE(SUM(source[Volume]),
all(source[Brand]),source[Brand]="XXXX")> 0 , TRUNC(CALCULATE(RANKX(
all(source[Brand]),
[Total Qty]), source[Brand]="XXXX")),0)
