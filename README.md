# bda_cw2_SavinduRAthnapriya
6DATA006C.1 Big Data Analytics
Student ID : 20232834 - Last digit = 4 
Dataset URL: https://www.kaggle.com/datasets/colabsss/warehouse-iot-multi-source-operations-data
Publisher	colabsss
Date accessed	12/20/2026
File name: "C:\Users\User\OneDrive\Desktop\Year-4\BigData_Analytics\bda_cw2\data\raw\warehouse_iot_dataset.csv"
Licence:https://creativecommons.org/publicdomain/zero/1.0/
##############
S C:\Users\User\OneDrive\Desktop\Year-4\BigData_Analytics\bda_cw2> $f = Get-ChildItem .\data\raw\*.csv | Select-Object -First 1
PS C:\Users\User\OneDrive\Desktop\Year-4\BigData_Analytics\bda_cw2> $lines = Get-Content $f.FullName
PS C:\Users\User\OneDrive\Desktop\Year-4\BigData_Analytics\bda_cw2> "File: $($f.Name)"
File: warehouse_iot_dataset.csv
PS C:\Users\User\OneDrive\Desktop\Year-4\BigData_Analytics\bda_cw2> "Total lines (incl. header): $($lines.Count)"
Total lines (incl. header): 2501
PS C:\Users\User\OneDrive\Desktop\Year-4\BigData_Analytics\bda_cw2> "Header: $($lines[0])"
Header: Timestamp,Warehouse_ID,Section_ID,Shelf_ID,Product_ID,RFID_Tag_ID,Current_Stock_Level,Stock_Capacity,Temperature_C,Humidity_%,Order_ID,Order_Quantity,Order_Fulfillment_Time_sec,Picking_Route_ID,Agent_ID,Transport_Delay_sec,Actual_Demand,Target
PS C:\Users\User\OneDrive\Desktop\Year-4\BigData_Analytics\bda_cw2>
