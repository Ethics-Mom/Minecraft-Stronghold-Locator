Created by Ethics Mom 10/26/2025
Open to public non commerical use and distribution


Code takes in a file "data.csv" formatted in this way:
Column1: X position
Column2: Z position
Column3: yaw
each row is a seperate measurement, no header.

be sure to set measurement errors for position and angle, otherwise chi2 test breaks.
just make them a realistic number based on the method (F3, spyglass, tickfreeze, F3+B, etc)

results are put into "results.txt" and are formatted this way:
Expected coordinates of the stronghold
Error elipse Lengths and vectors 
Chi2 ratio
