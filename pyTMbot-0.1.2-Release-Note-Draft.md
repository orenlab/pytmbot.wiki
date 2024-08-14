
A major release with many exciting and useful features.

## What's New

### 💡 Features
* We have added support for two-factor authentication, which is based on the Time-Based One-Time Password (TOTP) code. The code is generated using a QR code, which can be scanned by the user to add to the 2FA app. The input, verification, and session storage of the code are all performed by the bot, without any need for integration with third-party services.
* Thanks to the availability of two-factor authentication (2FA), we have added container management features such as starting, stopping, restarting, and renaming containers.
* Another role has been added to manage Docker containers, and I promise that the time will come when you won't need to make changes to the configuration after each release. Not all users can be granted this role, as it is known as the "super administrator".


###  🔌 Technical details
* Templates are now rendered faster - one instance of the Jinja2Renderer class at all. The cache is also shared (only templates and are stored in it)
* The bot's logging has been migrated from the standard Python module to Loguru.
* The Dockerfile has been optimized for a more flexible operation. We now support command line arguments when starting the bot.


To be continued...
