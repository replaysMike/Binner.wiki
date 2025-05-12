Binner supports the KiCad HTTP library api, which allows Binner to serve as a part repository.

## Getting Started

To enable Binner as a library source to KiCad, in Binner simply:

* go to "My Account" and scroll down to "User Tokens" and click the "+Create" button.

![image](https://github.com/user-attachments/assets/15afb540-802f-4905-8321-b367b22cb18d)


* choose "KiCad Api" as the token type, and optionally set custom timeouts if you like.

![image](https://github.com/user-attachments/assets/4b029e78-ed50-47c8-956c-4a0415ec108b)

* After generating a token click on "Download config" beside your token. This will download a file you can use inside KiCad.

![image](https://github.com/user-attachments/assets/9c65197d-6749-4111-b552-0cd33d289e3f)

* In KiCad - go to "Preferences" => "Manage Symbol Libraries..."

![image](https://github.com/user-attachments/assets/330bd753-b275-4b7f-9649-bbdaaf0a2c0f)

* click on the folder icon at the bottom to load the config file you just downloaded.

![image](https://github.com/user-attachments/assets/08587079-22a5-4e21-b2af-72eed98e0e5f)

You should see the Binner custom folder in the listing. Click OK to complete the setup (which can take up to 30 seconds).

![image](https://github.com/user-attachments/assets/749ed30d-d46d-4e9f-9a7c-d0fe4819c2ab)

Your parts should now appear in your Symbol Library in their own categories. Each category will be prefixed with "Binner - " and only categories that contain parts will be shown.

## Troubleshooting

If you see any errors after importing the config make sure that Binner is running. If its running, ensure your token is set to the correct value in the config file and that the port, protocol and IP/Hostname is set correctly.

Binner.kicad_httplib:
```json
{
  "meta": {
    "version": 1.0
  },
  "name": "Binner HTTP Library",
  "description": "A connected library of part information.",
  "source": {
    "type": "REST_API",
    "api_version": "v1",
    "root_url": "https://localhost:8090/kicad-api",
    "token": "MY_SECRET_TOKEN_HERE",
    "timeout_parts_seconds": 5,
    "timeout_categories_seconds": 10
  }
}
```