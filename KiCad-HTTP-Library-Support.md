Binner supports the KiCad HTTP api, which allows Binner to serve as a part repository.

## Getting Started

To enable Binner as a library source to KiCad, in Binner simply:

* go to "My Account" and scroll down to "Tokens" and click "Create Api Token".
* choose "KiCad Api Token" as the token type, optionally set custom timeouts if you like.
* After generating a token click on "Download config" beside your token. This will download a file you can use inside KiCad.
* In KiCad - go to "Preferences" => "Manage Symbol libraries..." and click on the folder icon at the bottom to load the config file you just downloaded.

You should now see parts appear in your Symbol Library in their own category. Each category will be prefixed with "Binner - " and only categories that contain parts will be shown.