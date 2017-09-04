## Creating and configuring key pairs

In Sinfonia, update, create and delete functions are signed and logged as transactions in the blockchain. By default, the tool comes pre-configured with a key pair called `sinfonia_public.pem`/`sinfonia_private.pem` which is used by the administrator of the system. For security purposes, you should instead generate your own key pair when at a production environment. To do this, you can use the client node `generateKeypair` helper function. On a Python console do:

    >>> from backChain.managementClient import *
    >>> generateKeypair('mykeypairname')

You should then see your new private key in the `backChain/keys` folder. Configure backChain to use it in `backChain/config.py` and every transaction from now on will be signed with it instead of the default key. You can also check the existing keys by running `listKeys()`.

## Auditing transactions


## Other functions