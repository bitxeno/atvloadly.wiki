1. How many apps can be installed with a free account?

> Each free Apple ID can register up to 10 apps and activate up to 3 apps simultaneously. Installing more than 3 will cause previously installed apps to become unavailable.

2. Installation failure after system upgrade.

> After upgrading the system, re-pairing is required. Generally, newly released systems are not supported. It is recommended to disable automatic system updates.

3. Can App-specific passwords be used for passwords? Is it more secure this way?

> Currently does not support it.

4. IPA crashes after installation

> If the IPA requires permissions such as CloudKit, only paid developer accounts can sign and enable them. After sideloading with atvloadly, the IPA's `Bundle Identifier` will be modified, and some IPAs may restrict this, causing crashes.

5. Unable to receive 2FA verification code

> This may have triggered Apple's risk control. It is recommended to create a new account and try again. Apple also has login restrictions for certain regions; you can try adding a proxy in the settings and try again.

6. Unable to find AppleTV

> Please turn off the VPN, restart the AppleTV, re-enter pairing mode, make sure **[Tool]** can detect devices of the `_apple-pairable._tcp` type, and pair again.
