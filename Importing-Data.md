# Importing data

Binner currently supports importing of your data from CSV, Excel or SQL insert file formats. Import/Export is located on the Home page.

> Import/Export page
>
><img src="https://user-images.githubusercontent.com/2531058/224522123-f3287ba7-2fc4-42e4-9f06-617866b50f18.png" height="256">

You can import files used previously by an export operation, or create your own file to use as an import source.

## CSV File Format

A header should be present in the CSV for best results.

```csv
#PartId,Quantity,LowStockThreshold,Cost,PartNumber,DigiKeyPartNumber,MouserPartNumber,Description,PartTypeId,MountingTypeId,PackageType,ProductUrl,ImageUrl,LowestCostSupplier,LowestCostSupplierUrl,ProjectId,Keywords,DatasheetUrl,Location,BinNumber,BinNumber2,Manufacturer,ManufacturerPartNumber,UserId,DateCreatedUtc
1,3,10,0,"LM358","","","",14,1,"","","","","",0,"","","Vancouver","1","2","","",0,2023-03-12 03:14:48
```

## Excel File Format

An excel file should have separate worksheet for each data type you are importing. To get an example of the data format, which is similar to the CSV format, try exporting some sample data from Binner.

## SQL File Format

A sql file should contain insert statements for each data type you are importing. 

Parts:
```sql
INSERT INTO Parts ("PartId", "Quantity", "LowStockThreshold", "Cost", "PartNumber", "DigiKeyPartNumber", "MouserPartNumber", "Description", "PartTypeId", "MountingTypeId", "PackageType", "ProductUrl", "ImageUrl", "LowestCostSupplier", "LowestCostSupplierUrl", "ProjectId", "Keywords", "DatasheetUrl", "Location", "BinNumber", "BinNumber2", "Manufacturer", "ManufacturerPartNumber", "UserId", "DateCreatedUtc") VALUES(1, 3, 10, 0, 'LM358', '', '', '', 14, 1, '', '', '', '', '', 0, '', '', 'Vancouver', '1', '2', '', '', 0, '2023-03-12 03:14:48');
```