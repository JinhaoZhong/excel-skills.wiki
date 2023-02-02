Welcome to the excel-skills wiki!

# INPUT
$A$1 表示取A1的数据，无论如何不会变  
$A1 固定A列，但行数可以变  
A$1 固定第一行，列可以变  

=PROPER(列行)  首字母大写  
=UPPER/LOWER(列行)  
ctrl click to choose multiple col  




## import file to excel  
eg, txt  
open, txt file, delimited(什么符号来分行/列), next, choose comma/ semic/..., check data preview  
if showing ##### mean not wide enough to show. choose all col then double click one col.


## Task	 :   Shortcut  
Close a workbook :  Ctrl+W  
Open a workbook	: Ctrl+O  
Save a workbook	 :  Ctrl+S   
Copy	: Ctrl+C  
Cut	: Ctrl+X  
Paste:  Ctrl+V  
Undo	:   Ctrl+Z  
Remove cell contents:  Delete  
Bold : Ctrl+B  
Open context menu : Shift+F10  
Expand or collapse the ribbon : Ctrl+F1  
Move up one cell in the worksheet : Up arrow key  
Move down one cell in the worksheet : Down arrow key  
Move one cell left in the worksheet : Left arrow key  
Move one cell right in the worksheet	:    Right arrow key  
Move to the edge of the current data region  :  Ctrl+Arrow key (e.g. Ctrl+Down arrow)  
in the worksheet (e.g. end of column)	
Move to the last cell on a worksheet	:   Ctrl+End  
Move to the beginning of a worksheet	:    Ctrl+Home  
Extend the selection of cells to the last used :  Ctrl+Shift+End  
cell on a worksheet (lower right corner)	
Move to the cell in the upper-left corner of   
the window (when Scroll Lock is On)	:    Home+Scroll Lock  
Move one screen down in a worksheet	:    Page Down  
Move one screen up in a worksheet	:          Page Up  
Move one screen to the right in a worksheet :     Alt+Page Down  
Move one screen to the left in a worksheet	:     Alt+Page Up  
Move to the next sheet in a workbook	:       Ctrl+Page Down  
Move to the previous sheet in a workbook :    Ctrl+Page Up  
Edit the active cell and put the cursor  
at the end of the cell’s contents	:       F2  
Enter the current time	:   Ctrl+Shift+colon (:)  
Enter the current date	: Ctrl+semi-colon (;)  

ctrl end : 去表格右下角  
ctrl home: 去表格左上角  
ctrl ↑: 选中列第一行  
ctrl ↓: 选中列最后一行  


# PivotTable  
Select whole datasheet, insert, pivotTable  
one the right side, drag field to row/col make change of pivotTable  
如果要看列和列之间关系， 先拉的列包含后拉的列  
## chart in pivorTable  
### area charts  
creat pivotTable, filter to choose cols, PivotTable analyze, area chart  
In left bot coner, make pivot chart, filter, choose field, 确定后立刻显示  
### col chart
create pivottable, filter the field to get specific data, pivotTable analyze, pivotchart ,col chart.  
change chart: design to change design




# cleaning

合并列， 在你要合并的列后面Insert 一列，然后输入前面列同一行数据，通常会可以下拉/enter完成  
splitting cols, 选split col, data, text to columns, delimited, next, 选delimied 符号, choose destination, finish  
split col using function: add col name, =LEFT(A2, SEARCH(" ",A2,1))/=RIGHT(A2,SEARCH(A2,LEN(A2)-SEARCH(" ", A2,1))  
也就是从左开始， =LEFT(列行, SEARCH("分隔标志", 列行, 1)), 右边开始=RIGHT(列行,SEARCH(列行,LEN(列行)-SEARCH("分隔标志", 列行,1)) 

## find empty row  
select whole datasheet, select col, data, text filters, only choose blank, ok  
then shows the row num of empty row  

## find duiplicate row  
### 1
select col that has no duiplicate, conditional formatting, hight light cells rules, duiplicate value  
then duiplicate value will hightlight
### 2
select whole datasheet, data, remove duiplicate, choose cols.
### 3 
search then replace

## filters  
custom filters: filters, number filters, customer filters, then choose condition c 

## sort
choose col, data, increase/decrease order  
**需要多列一起sort**：  
choose whole data sheet, data, custom sort, add condition

## if/ifs function  
=IF(condition, "return value", "otherwise")  
eg: IF(A2>100,"OVER 100", "LOWER 100")  
**NEST IF:**
=IF(condition,"return", IF(condition,"return", IF(condition,"return")))  
IF(A2>100,"LARGE", IF(A2>50,"MID", IF(A2>0, "LEAST")))  
**IFS≈ if elseif** 
=IFS(A2>100,"LARGE", A2>50,"MID", A2>0,"LEAST")  

## count  
=COUNTIF(FROM:TO,"VALUE")  
eg: COUNTIF(A1:A8,"SB")  

## SUMIF  
=SUMIF(FROM:TO,"condition")  
eg: SUMIF(A2:A6,">66")

## VLOOKUP (vertical lookup)  
=VLOOKUP(LOOKUP VALUE, LOOKUP RAGE, LOOKUP AT WHICH COL, FALSE)____FALSE=exact same, TRUE, approximate  
eg: =VLOOKUP(A6, A16:P31, 6) = VLOOKUP(value in A6, FROM A16 TO P31, LOOKUP IN THE 6 COL)  
VLOOKUP, 找表格A6的值，在A16到P31这个区域内找，然后找A6值对应行，从A6数起（A6的位置为第一列）第六列的数据  
if lookup value in same col/row, use $ in function

## HLOOKUP (horizontal lookup)  
similar to VLOOKUP  


## color condiction  
choose col, home, conditional format, new rule, choose rule type, fill color.  
adding another rule, select manage rule, similar steps...

# data visualize in Excel(chart)  

## line/pie/col chart  
change into table (or not, set filter to all header) 
shift click to choose multiple col, insert choose chart type  
double click chart, format, to change/label...the chart 
change chart title: double click title  

## tree chart  
compare values across hierachy lvs, show as rectangles
choose cols, insert, tree chart, 左上角 add chart element(labels)  

## scatter charts  
compare two sets of num data, show relationships, commonly use to compare statistical/scientific/engineering data  
select cols, insert, scatter, 左上角 add chart element(labels)  

## histograms  
show distribution of data, bar chart compare data, histograms display data distribution  
choose cols, insert, histogram, 左上角 add chart element(labels)  
双击图, format axis, axis options, 修改坐标轴数据  

## filled map charts  
把数据显示到地图上（eg:哪个国家/省买车最多） 
selects cols, insert, charts, maps, filled map

## sparkline  
show data trent, max/min  
select cols, inserts, sparklines, lines, location range(where to show to sparkline) click cell or type($H$2)  
find min/max  
choose whole datasheet, sparkline, min/max point will shows in sparkline  

## dashboard  
offer insights into data, alert trends and patterns, dynamically update data, shows centralized consolidated view of business data  
clean data, error-free, no blank row/cols, format as table, create pivot tables, create several visualization to dashboard  
keep chart in dashboard in same style, just key info