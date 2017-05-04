In order to develop and deploy icare, you need a valid Google Maps JavaScript API key. Get one at [this address](https://developers.google.com/maps/documentation/javascript/get-api-key).

Please make sure you improve your app's security, restricting the key's usage in the [API Console](https://console.developers.google.com/apis/credentials).

### Heroku

If you already deployed your application to Heroku, you need to upgrade to icare >= 0.53.0 and configure the `GOOGLE_MAPS_API_KEY` environment variable:

```
heroku config:add GOOGLE_MAPS_API_KEY=CHANGEME_WITH_YOUR_GOOGLE_MAPS_API_KEY
```