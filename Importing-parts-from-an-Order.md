# Importing parts from an Order

Binner supports importing parts from Orders you have placed on DigiKey or Mouser. As long as you have configured the [API Integrations](Configuring-API-Integrations) you will be able to use these tools.

## DigiKey / Mouser

Simply enter a valid sales order number and we will fetch the parts in your order, and you will be presented with a screen allowing you to select the parts you want to import. We will load all details about each part which will be used if the part does not already exist in your inventory. If it already exists, the quantity will be appended to your inventory.

Neither API provides order dates unfortunately, those are the only limitations.