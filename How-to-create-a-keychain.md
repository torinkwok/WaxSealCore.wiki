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
    createKeychainWithURL: [ [ [ NSBundle mainBundle ] bundleURL ] URLByAppendingPathComponent: @"EmptyKeychainForWiki.keychain" ]
               passphrase: @"waxsealcore"
           becomesDefault: NO
                    error: &error ];

if ( !error )
    [ [ WSCKeychainManager defaultManager ] addKeychainToDefaultSearchList: emptyKeychain error: &error ];

if ( emptyKeychain.isValid )
    [ [ WSCKeychainManager defaultManager ] deleteKeychain: emptyKeychain error: &error ];
NSAssert( !error, error.description );
```## Get login.keychain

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
    createKeychainWithURL: [ [ [ NSBundle mainBundle ] bundleURL ] URLByAppendingPathComponent: @"EmptyKeychainForWiki.keychain" ]
               passphrase: @"waxsealcore"
           becomesDefault: NO
                    error: &error ];

if ( !error )
    [ [ WSCKeychainManager defaultManager ] addKeychainToDefaultSearchList: emptyKeychain error: &error ];

if ( emptyKeychain.isValid )
    [ [ WSCKeychainManager defaultManager ] deleteKeychain: emptyKeychain error: &error ];
NSAssert( !error, error.description );
```