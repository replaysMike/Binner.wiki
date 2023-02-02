# Welcome to the Binner wiki!

Binner is an open-source parts inventory management system for makers, hobbyists and professionals. Use it to keep track of your inventory, know what you have on-hand and quick access to datasheets and reordering.

Binner supports several API integrations to pull parametric data and datasheets on your parts as you add them. You can even import your parts from existing orders on DigiKey or Mouser!

## Screenshot

![Binner](https://github.com/replaysMike/Binner/wiki/binner-v2.1.png)

## Why Binner was created

There aren't many free options for inventory management specific to electronics, especially something I can run at home. Some people resorted to using something simple like Excel, which is fine if you don't have very many parts. I wanted something simple to use that had the capability to do advanced things like tell me when I need to reorder certain parts, keep datasheets on hand, print labels, etc. I have about a dozen parts drawers that are fairly organized but I needed a system to keep things easy to find. I also didn't want a lot of requirements - no need to install a specific web server or introduce database dependencies. It just runs!

## Does it only handle electronics?

Currently it was just built to handle electronics and inventory issues specific to that field. However I've been asked to add support for chemistry and possibly even retail though I'd like for this project to stay fairly specific to prevent feature creep.

## Parts Integrations

Binner is best with integrations. By default it comes with support for the Swarm Api, which is a free parts information api provided by [Binner.io](https://binner.io). Additionally it can be integrated with DigiKey, Mouser, Octopart and Arrow (soon) but you'll have to register your own api keys and enable them.

The Inventory page is where you will find most of this useful. As you add parts to your personal inventory, metadata will automatically be searched and attached to your part. You'll have datasheets, pinouts, schematics and more right where you need it. Print labels for each part in your inventory to keep things neat and easy to find.

![Binner](https://github.com/replaysMike/Binner/wiki/Inventory.png)


## Barcoding

Binner supports some barcoding features. Labels can be printed with generated barcodes (128), and you can scan them to see quantities in Binner. You can also update inventory using barcoding features and I will create a Wiki entry specific to this. Almost any wireless/bluetooth USB barcode scanner will work.

## Contributing

PR's and creating Issues are welcome! This is a personal project that started small but I kept thinking of more things I could add to it, and it started becoming very useful to me. I know many other makers may want other things out of it so please suggest or contribute.
