# Generate SSL Certificate for HTTPS connections
This article mainly tells you how to generate an SSL Certificate if you enabled HTTPS connection.
***
## Step 1 - open console
On Windows, press Win+R, type `powershell` and press enter.

On MacOS, press Cmd+Space, type `Terminal` and press enter.

On Linux, open Terminal.

## Step 2 - generate openssl certificate
1. Type `cd path/to/your/server/folder` and press Enter.
2. Enter this command in your console and press enter.
`openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 100000000000 -nodes`
3. Fill the options
4. Check `cert.pem` and `key.pem`, they should in the same directory as `D2Lib.py`
5. Change the port of your server to `443`(if you use a domain or NAT, you need to do this)
6. Fire your server up

***CAUTION: In some modern browsers like Chorme or FireFox, a warning will appear and tells you `Your connection is not private!`. This because the certificate you've generated haven't finished the third-party verified.

Normally, you can click `Advance`->`Continue to this site` to keep going. But if sometimes your browser didn't show this option, please check out [How to force your system to trust your certificate](https://github.com/ArthurZhou/D2Lib/wiki/How-to-force-your-system-to-trust-your-certificate)***
