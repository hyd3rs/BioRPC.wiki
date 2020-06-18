bioUser is a key in biorpc.yml. It defines the ``state`` portion of the Rich Presence [the text field under your custom Details thing].

## How to use bioUser
By default, BioRPC automatically recognizes your Discord user and automatically grabs the corresponding dsc.bio user URL. If you need to specify a different dsc.bio link, replace "autoDetect" with the bio username [your dsc.bio without the dsc.bio part].

If you need to add a custom link or some custom text in the State field, then add csurl:// before your content in the bioUser field.