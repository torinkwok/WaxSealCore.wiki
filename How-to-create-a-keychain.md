## Get login.keychain

![login](http://i.imgbox.com/hrrc4i5l.png)

```objective-c
WSCKeychain* loginKeychain = [ WSCKeychain login ];
```

## Get System.keychain

![system](http://i.imgbox.com/qwV7rYX7.png)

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