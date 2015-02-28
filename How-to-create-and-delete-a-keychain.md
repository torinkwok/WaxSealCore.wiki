### Get login.keychain

![login](http://i.imgbox.com/6cTJvPaa.png)

```objective-c
WSCKeychain* loginKeychain = [ WSCKeychain login ];
```

### Get System.keychain

![system](http://i.imgbox.com/zuyIaNXp.png)

```objective-c
WSCKeychain* systemKeychain = [ WSCKeychain system ];
```

### Create an Empty Keychain

#### With Passphrase

```objective-c
NSError* error = nil;

// Create an empty keychain
WSCKeychain* emptyKeychain = [ [ WSCKeychainManager defaultManager ]
    createKeychainWithURL: [ [ [ NSBundle mainBundle ] bundleURL ] URLByAppendingPathComponent: @"EmptyKeychainForWiki.keychain" ]
               passphrase: @"waxsealcore"
           becomesDefault: NO
                    error: &error ];
```

#### With User Interaction

```objective-c
NSError* error = nil;

// Create an empty keychain
WSCKeychain* emptyKeychain = [ [ WSCKeychainManager defaultManager ]
    createKeychainWhosePassphraseWillBeObtainedFromUserWithURL: [ [ [ NSBundle mainBundle ] bundleURL ] URLByAppendingPathComponent: @"EmptyKeychainForWiki.keychain" ]
                                                becomesDefault: NO
                                                         error: &error ];
```

This method will display a passphrase dialog to user like following screenshot.

![asked-for-passphrase](http://i.imgbox.com/3l1TNvp4.png)

======

Now we can see this keychain in the Keychains list of Keychain Access utilities:
```objective-c
// If creation is success
if ( !error )
    // Add the new keychain to current default search list,
    // that means we can see this keychain in the Keychains list of Keychain Access utilities
    [ [ WSCKeychainManager defaultManager ] addKeychainToDefaultSearchList: emptyKeychain error: &error ];
```

![EmptyKeychainForWiki](http://i.imgbox.com/AVB96Jke.png)

### Delete this Keychain

```objective-c
// If the keychain is still valid
if ( emptyKeychain.isValid )
    // Delete it permanently
    [ [ WSCKeychainManager defaultManager ] deleteKeychain: emptyKeychain error: &error ];
NSAssert( !error, error.description );
```