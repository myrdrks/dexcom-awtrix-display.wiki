# Installation
Start by flashing the Awtrix 3 custom firmware onto the Clock by following these simple steps: https://blueforcer.github.io/awtrix3/#/quickstart

Once installed, access the web user interface (UI) via http. The IP address, which will be displayed on the clock when you power on the device, should be used for this.
Example: http://192.168.178.212

# Configuration
Navigate to the `MQTT` tab.
Enter your MQTT Broker's host address, username, and password, along with the MQTT prefix that was configured in the .env variable within the Docker container.

[Choose an icon](https://developer.lametric.com/icons) and copy its ID.
Proceed to the `Icons` tab, paste the copied ID (e.g., 8192), and click on 'Preview' to ensure that the icon is accurate. Then, hit 'Download'.

Complete 🎉