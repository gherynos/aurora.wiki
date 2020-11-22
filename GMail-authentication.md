In order to authenticate to GMail, Aurora requires the following:
* Client ID
* Client Secret
* Authorization code.

## Steps to obtain `Client ID` and `Client Secret`

* Open the [Google API Console Credentials page](https://console.developers.google.com/apis/credentials).
* Click **Select a project**, then **NEW PROJECT**, and enter a name for the project, and optionally, edit the provided project ID. Click **Create**.
* Select the **Library** page in your API project, and enable the **GMail API**.
* On the Credentials page, select **Create credentials**, then **OAuth client ID**.
* You may be prompted to set a product name on the Consent screen; if so, click **Configure consent screen**, supply the requested information, and click **Save** to return to the Credentials screen.
* Select **Desktop app** for the **Application type**, and enter any additional information required.
* Click **Create**.
* On the page that appears, copy the **client ID** and **client secret** to your clipboard, as you will need them when you configure your application.

_(steps taken from [Google AdWords API authentication guide](https://developers.google.com/adwords/api/docs/guides/authentication))_

## Steps to obtain `Authorization code`

* After Client ID and Client Secret has been inserted, the application will show an URL.
* Enter the URL in a browser and, if not already, login to Google.
* Authorize the application.
* Copy the response code from the webpage and paste it in the dedicated text field.
