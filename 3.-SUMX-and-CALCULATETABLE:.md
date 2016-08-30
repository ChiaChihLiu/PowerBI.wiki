以某年為基準, 其他日期與其進行比較

code如下:

SUMX( CALCULATETABLE(source, source[Year]="2012"), source[Volume])

以2012為基準, 其他年度與其加總比較



