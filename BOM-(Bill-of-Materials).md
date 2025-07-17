BOM, or Bill of Materials, allows you to manage all of the parts in your project and give you cost information, status on your inventory, and PCB management. Your BOM tracks the quantities used in your project, allows you to consume those parts as you produce PCB's, determine if you have enough inventory to create the number of PCB's you want to produce, and create PCB serial numbers.

## Getting Started

The first thing you need to do is create a Project. Click on the `BOM` icon on the home page. 

* Create your first project by clicking the `+ Add BOM Project` button.

<img width="1007" height="652" alt="image" src="https://github.com/user-attachments/assets/113452b9-3750-4ae3-b305-228c77adfc21" />

Fill in your project details - only a name is required. Adding additional information is purely for your reference. You may associate a BOM with a location, as well as a color which will be displayed on the BOM management page.

After adding your project, click on it in the list below to view the BOM interface.

<img width="1014" height="736" alt="image" src="https://github.com/user-attachments/assets/56736e6e-987d-4ab1-9029-b45d37596831" />

The BOM page allows you to add PCB's and parts. If your project has multiple PCB's, you can create and track parts for each PCB. You can download your BOM to an Excel file, or CSV for when it comes time to order out of stock items or import it into another system.

### Important Concepts

* Multiple PCB's can be created per project, but you can also use no PCB's.
* Parts can be assigned to a PCB, or not assigned to any PCB. These are called Unassociated parts and are still part of your BOM.
* Producing a PCB means you are physically assembling a PCB which will take parts out of your inventory.

## Creating a BOM _without_ PCBs

If you choose to create your BOM without PCBs, you still have access to most features _except_ for serial number generation and tracking. You can also mix using PCBs and not using PCBs in the same BOM - unassociated parts are essentially treated as a PCB.

### Add a part

The Add Part dialog is for adding a part to your BOM. Here you can select a PCB (optionally) the part belongs to, the quantity of the part needed for your PCB, and additional designators or notes you may want to provide.

#### Adding a part from your inventory

Here we have searched our inventory for any part starting with `LM` and have found two items. We want to add an LM358 to our BOM so click the LM358 row to indicate you would like to add this part to your BOM.

<img width="1001" height="777" alt="image" src="https://github.com/user-attachments/assets/e9827d05-86fa-4c8d-a4de-788ab881757a" />

#### Adding a part not in your inventory

You can also add parts you have not entered into your inventory yet. Below we have searched for the part `LM741` and it is not found in your inventory.

Clicking Add on a non-inventory part will display the following dialog:

![image](https://user-images.githubusercontent.com/2531058/231601255-33ebaef2-42e7-4b6e-a72e-1de05005a1fd.png)

Click OK to add the part to your BOM.

#### Producing a PCB

Below we can see that we have added 2 parts to our BOM. In the black overview area we are being told we have all parts in stock, and that we can produce our BOM 1 time. In this case, we have not assigned any parts to a PCB so we intend to produce all parts onto a single unspecified PCB. If we have added multiple PCBs to our system this overview will tell you how many times you can produce your BOM before you run out of parts, and which PCB has the lowest number of parts in our inventory.

<img width="1012" height="692" alt="image" src="https://github.com/user-attachments/assets/875e6d42-ee1f-4a2e-9aa7-bac5db2dad22" />

Let's try producing a PCB. Click on the `Produce PCB` button.

You will be shown the Produce PCB dialog.

![image](https://user-images.githubusercontent.com/2531058/231601398-ec2f381f-1c48-4639-9257-f19a4bf4d7d4.png)

Because we have not added any PCB's, we should choose the All or Unassociated options under Select PCB(S). All means to produce everything in your BOM (all defined PCB's as well as unassociated parts). Unassociated parts in this case has the same meaning, as we only have unassociated parts in our BOM.

Enter the quantity you plan to produce. Here we will produce a quantity of 1 as we do not have enough parts for more than that. 

![image](https://user-images.githubusercontent.com/2531058/231603245-b0525fe8-2bd0-457e-bbf6-308bf74fd696.png)

No serial numbers will be generated, as that is only an option for when you produce a PCB. Click on the `Produce` button.

![image](https://user-images.githubusercontent.com/2531058/231603152-f737e0b3-78d8-4abe-bbc7-239ead0b48dd.png)

Now we can see we our inventory was reduced by the total number of parts needed to produce our BOM. We have 1 out of stock part - in this case `LM741` and we must purchase more and add them to our inventory.




## Creating a BOM _with_ PCBs

BOM's are even more useful when you utilize PCBs. They are very easy to use, even if you only have 1 PCB in your project as they can create and track serial number generation for you. You can also add unassociated parts (not assigned to a PCB) should you need to, they will be treated as an extra PCB.

### Create a PCB

Click on the `Create PCB` button.

![image](https://user-images.githubusercontent.com/2531058/231605796-5b67a832-4a87-4c01-bb6d-9895a296b025.png)

Enter a name, here we will use `Power Supply`. Enter an optional description. Additionally you can specify the quantity of the PCB that is required to produce your BOM - normally this is `1`. But in special cases such as an audio amplifier board, you may have 2 of the same PCB's required for your BOM project (left and right channels). The quantity will be treated as a multiplier of the parts assigned to this PCB. You can specify a serial number format of your choice, this value will be incremented from the right most portion of the format you specify. Cost is used for cost projections of your BOM.

Repeat this step by also creating a PCB named `Sensor Board` with a quantity of 1.

### Add a part

The Add Part dialog is for adding a part to your BOM. Here you can select a PCB the part belongs to, the quantity of the part needed for your PCB, and additional designators or notes you may want to provide. Select the `Power Supply` PCB we just created.

#### Adding a part from your inventory

Here we have searched our inventory for any part starting with `LM` and have found two items. We want to add an LM358 to our BOM so click the LM358 row to indicate you would like to add this part to your BOM.

![image](https://user-images.githubusercontent.com/2531058/231606379-1e58e30e-74c9-4976-ac08-6b8089721b93.png)

#### Adding a part not in your inventory

You can also add parts you have not entered into your inventory yet. Below we have searched for the part `LM741` and it is not found in your inventory.

![image](https://user-images.githubusercontent.com/2531058/231606508-7cc10782-874b-496e-a159-3006a39817ab.png)

Clicking Add on a non-inventory part will display the following dialog:

![image](https://user-images.githubusercontent.com/2531058/231606536-eb1f209a-6fdf-45ad-bf9e-6fa83c36ffb3.png)

Click OK to add the part to your BOM.

#### Producing a PCB

Below we can see that we have added 2 parts to our BOM in the `All` tab. The `Power Supply` tab should also show 2 parts, and we have not assigned any parts to the `Sensor Board` yet.

In the black overview area we are being told we have all parts in stock, and the Power Supply PCB is lowest on inventory. We are also shown that we can produce our entire BOM 1 time. This overview will tell you how many times you can produce your BOM before you run out of parts, and which PCB has the lowest number of parts in our inventory for your reference.

![image](https://user-images.githubusercontent.com/2531058/231606987-bde8254d-ccda-4c09-9f47-3d13d22dfe67.png)

Let's try producing a PCB. Click on the `Produce PCB` button.

You will be shown the Produce PCB dialog.

![image](https://user-images.githubusercontent.com/2531058/231607028-65c0f273-b46d-4f34-b151-bf43a8337a89.png)

Select the `Power Supply` PCB. We could choose `All` means to produce everything in your BOM (all defined PCB's as well as unassociated parts). An overview will be displayed in the dialog for each PCB you are producing, and if you have enough parts to produce the quantity of boards.

Enter the quantity you plan to produce. Here we will produce a quantity of 1 as we do not have enough parts for more than that. 

![image](https://user-images.githubusercontent.com/2531058/231607257-5e87c30c-5128-4064-8bd1-25647347c8e7.png)

You are shown the next serial number that will be generated for each PCB you produce. Click on the `Produce` button.

![image](https://user-images.githubusercontent.com/2531058/231607424-90ee9b00-0dc4-4421-a832-b0a80c085074.png)

Now we can see we our inventory was reduced by the total number of parts needed to produce our BOM. We have 1 out of stock part - in this case `LM741` and we must purchase more and add them to our inventory.

## Importing from an external BOM (Bill of Materials) file

If you use popular editing software such as KiCad or EasyEDA, you can import the BOM's generated by their software.

Click on the "Import BOM Project" button 

<img width="139" height="33" alt="image" src="https://github.com/user-attachments/assets/124e27ae-6855-4530-b21a-b484ad48c551" />

You can specify the name of the project you want to create using the external BOM file.

<img width="1015" height="654" alt="image" src="https://github.com/user-attachments/assets/51e8e6f2-1be1-4e17-928f-b662ea72ff54" />

Drag and drop the CSV or Excel formatted file into the upload box (or click it to select).

### Supported File Formats

Binner supports KiCad (comma and semicolon delimited), EasyEDA and other EE software export formats. As long as the file has a header in the first row it will be detected and imported.

Any CSV or Excel file that generates the following headers will be detected:

**Part Numbers:** 

`"Value", "Designation", "MPN", "Manufacturer Part", "Supplier Part", "Manufacturer_Part_Number", "PartNumber", "Mfr Part", "P/N", "Mouser P/N", "Digikey Part Number", "Part Number"`

**Quantities:**

`"Qty", "Quantity", "Qty Required", "Quantity Per PCB"`

**Reference/Designators:**

`"Reference", "Designator", "SchematicReferenceId", "References", "Board ID"`

**Notes:**

"Note", "Datasheet", "Supplier and ref", "Comment"

**Footprints:** 

`"Footprint"`
