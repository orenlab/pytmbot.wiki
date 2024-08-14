
A major release with many exciting and useful features.

## What's New

### 💡 Features
* We have added support for two-factor authentication, which is based on the Time-Based One-Time Password (TOTP) code. The code is generated using a QR code, which can be scanned by the user to add to the 2FA app. The input, verification, and session storage of the code are all performed by the bot, without any need for integration with third-party services.
* Thanks to the availability of two-factor authentication (2FA), we have added container management features such as starting, stopping, restarting, and renaming containers.

###  🔌 Technical details
* Templates are now rendered faster - one instance of the Jinja2Renderer class at all. The cache is also shared (only templates and are stored in it)
