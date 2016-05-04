### Create

To work with PhoneGap Build from CLI you should have PhoneGap access token. To get one use 

>`appsngen phonegap access [authToken]`<br />

To get PhoneGap authentification token follow this [instruction](https://github.com/appsngen/developers-documentation/wiki/How-to-get-PhoneGap-Authentication-Tokens).

To create PhoneGap Build application use 

>`appsngen widget remote register [name]`

where `[name]` optional parametr to work with widget by name, 
optionally you can pass `--key-ios <keyId>`, `--key-android <keyId>` to sign the application with specified key.

To get information about available keys use 

>`appsngen widget remote keys`

### Build

To build existing application use 

>`appsngen widget remote build [name]` 

where `[name]` optional parametr to work with widget by name, 
to skip uploading step use `--noupload`,
to run build for specific platform use `--platform <platform>`

### Download

To download application for specified platform use

> `appsnegn widget remote download [name] <platform>`

where `[name]` optional parametr to work with widget by name, 