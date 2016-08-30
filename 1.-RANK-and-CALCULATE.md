Welcome to the PowerBI wiki!


Rank =
RANKX(all(source[Brand]),[Total Qty])

Rank by Brand =
CALCULATE(RANKX(all(source[Brand]),[Total Qty]), source[Brand]="XXXX")

Qty by Brand =
CALCULATE(sum(source[Volume]), source[Brand]="XXXX")

TOP N =
TOPN ( N, ALL (source[Brand]), [Total Qty] )

Some cases need to be carefully: 當Dem為空時,要特別注意有可能沒有配對到而造成Rank錯誤

IF(CALCULATE(SUM(source[Volume]),
all(source[Brand]),source[Brand]="XXXX")> 0 , TRUNC(CALCULATE(RANKX(
all(source[Brand]),
[Total Qty]), source[Brand]="XXXX")),0)
