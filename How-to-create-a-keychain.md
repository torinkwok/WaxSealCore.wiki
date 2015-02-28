## Get login.keychain

![login](http://i.imgbox.com/Qsv8pOvZ.png)

```objective-c
WSCKeychain* loginKeychain = [ WSCKeychain login ];
```

## Get System.keychain

![system](http://i.imgbox.com/qtktGFDd.png)

```objective-c
WSCKeychain* systemKeychain = [ WSCKeychain system ];
```

## Create an empty keychain with passphrase

```objective-c
NSError* error = nil;

WSCKeychain* emptyKeychain = [ [ WSCKeychainManager defaultManager ]
    createKeychainWithURL: [ [ [ NSBundle mainBundle ] bundleURL ] URLByAppendingPathComponent: @"Keychain for Wiki.keychain" ]
               passphrase: @"waxsealcore"
           becomesDefault: YES
                    error: &error ];
```