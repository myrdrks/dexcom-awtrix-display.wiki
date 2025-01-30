## 🚀 Setup Docker Container
1. Clone the repository: `git clone https://github.com/myrdrks/dexcom-awtrix-display`
2. Navigate to the cloned directory: `dexcom-awtrix-display`
3. Make a copy of the example.env file and rename it as `.env`

## 🔑 Create a Dexcom App
1. Register for a Dexcom [developer account](https://developer.dexcom.com/user/register)
2. In your Dexcom account, create a [new app](https://developer.dexcom.com/account/apps)

## ⚙️ Docker Container Configuration
1. Open the .env file and insert your Dexcom App credentials:
* CLIENT_ID
* CLIENT_SECRET
2. Replace REDIRECT_URI with your local IP address (where the Docker container is deployed) followed by /dexcom.
example:
`http://192.168.178.123:3000/dexcom`
3. Use the same URL as CALLBACK_URL in the .env file.

## ▶️ Start the Docker Container
1. In the dexcom-awtrix-display directory, launch the container in detached mode: `docker-compose up -d`
2. Obtain the Docker container ID by running: `docker ps`
Example output:

| CONTAINER ID  | IMAGE                             | COMMAND                   | CREATED     | STATUS     | PORTS                          | NAMES                        |
|--------------|----------------------------------|---------------------------|------------|-----------|--------------------------------|------------------------------|
| c7c2733de7d0 | dexcomawtrixdisplay_app         | "docker-entrypoint.s…"    | 2 hours ago | Up 2 hours | 0.0.0.0:3330->3000/tcp        | dexcomawtrixdisplay_app_1    |

* Use `docker logs c7c2733de7d0` to view logs.
* If DISPLAY_QR_CODE=true, you can scan the displayed QR Code with your phone. Alternatively, open the shown URL.
* Authenticate in the app to be redirected to the Docker container's address.
* Ensure your phone and Docker container share the same network.

Please be aware that if you're using Portainer, the QR code might be made unreadable due to the console output's line height. In this case, resort to using the URL directly.