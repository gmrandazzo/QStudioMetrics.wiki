QStudioMetrics use a simple CSV/TXT file as input.

To understand your data in the interactive plots you need to specify column names and row names.
If not, the program will automatically assign names in an incremental order.

The input file could be prepared using a simple text editor, excel or libreoffice.

CSV file example
----------------

This file is a CSV (comma separated value) file. 
The first row contains the feature and target names.
These are string and/or numbers and are placed always in the first row.
The first column instead contain the object/instance names.
Also this field should be in the first column and can be string and/or numerical.

```
Object names,Feature1,Feature2,Feature3,Feature4,Target
PR82,0.755830946,0.544873145,0.964804722,0.900755535,0.5
LQ11,0.134248716,0.570449339,0.085274759,0.503514713,1
AI59,0.364234203,0.762260962,0.04300339,0.337839136,2.5
LD24,0.405018095,0.794008281,0.370740536,0.719247802,3
MO68,0.321753728,0.375721992,0.715981877,0.441856513,9
XU39,0.888880124,0.831785673,0.726975265,0.310935586,2.8
UW39,0.569321884,0.344717747,0.807972191,0.629565538,4.7
SK29,0.358992615,0.651423818,0.395507157,0.458669091,8.5
OO53,0.930897095,0.916659561,0.42185534,0.677166338,5.5
```

To import this file in QStudioMetrics:
1. save this file as "example1.csv" and place it in your desktop.
2. click on File -> New project
3. insert a project name
4. click on "Import table"
5. click on "Open" and select the file "example1.csv" in your desktop.
6. click on "First column contain object names"
7. click on "First row contain column names"
8. In separator select the "," (comma) character. The preview will automatically show how the imported file will looks like. 
9. click on "Ok"
10. click on "Finish"


Now, you will have in your "Project View" the project name and if you click on the "arrow" a cascade will open. 
In this cascade you will find your "file" imported.
Click on the file name "example1" with the right button of your mouse you can interact with this file.


[Home](https://github.com/gmrandazzo/QStudioMetrics/wiki)
