## English
- Clone the repository: `git clone https://github.com/myrdrks/dexcom-awtrix-display`
- Navigate to the directory: `cd dexcom-awtrix-display`
- Duplicate the `example.env` file and rename as `.env`
- Sign up for a Dexcom [developer account](https://developer.dexcom.com/user/register)
- Create a [new app](https://developer.dexcom.com/account/apps) within your Dexcom account
- Insert _Client ID_ and _Client Secret_ from your new app into the corresponding fields in your `.env` file
- Replace _Redirect URI_ with your local IP address (where the Docker container is deployed), followed by '/dexcom'. For instance, http://192.168.178.123:3000/dexcom
- Use the above URL as CALLBACK_URL in the `.env` file

## German
- Klone das Repository: `git clone https://github.com/myrdrks/dexcom-awtrix-display`
- Navigiere in das Verzeichnis: `cd dexcom-awtrix-display`
- Dupliziere die Datei `example.env` und benenne sie als `.env` um
- Melde dich für ein Dexcom [Entwicklerkonto](https://developer.dexcom.com/user/register) an
- Erstelle innerhalb deines Dexcom Kontos eine [neue App](https://developer.dexcom.com/account/apps)
- Füge _Client ID_ und _Client Secret_ von deiner neuen App in die entsprechenden Felder in deiner `.env`-Datei ein
- Ersetze _Redirect URI_ mit deiner lokalen IP-Adresse (wo der Docker-Container bereitgestellt wird), gefolgt von '/dexcom'. Zum Beispiel, http://192.168.178.123:3000/dexcom
- Verwende die oben genannte URL als CALLBACK_URL in der `.env`-Datei