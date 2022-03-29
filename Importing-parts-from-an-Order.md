# Importing parts from an Order

Binner supports importing parts from Orders you have placed on DigiKey or Mouser. As long as you have configured the [API Integrations](Configuring-API-Integrations) you will be able to use these tools.

## DigiKey

Enter a valid sales order number and we will fetch the parts in your order, and you will be presented with a screen allowing you to select the parts you want to import.

## Mouser
Mouser only supports `Web Order #` so make sure when importing that you are using the `Web Order #` (and not the `Sales Order #`).

# Importing

You will be presented with a screen allowing you to select the parts you want to import.

![Order Import](https://github.com/replaysMike/Binner/wiki/order-import-example.png)

We will load all details about each part which will be used if the part does not already exist in your inventory. If it already exists, the quantity will be appended to your inventory. 

Neither API provides order dates unfortunately, those are the only limitations.

