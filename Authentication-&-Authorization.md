Our App is registered as `SoundFish`. Now we have a Client ID.

Here are some resources that are important to implement the authentication/authorization part of the application:

* [API of SoundCloud](https://developers.soundcloud.com/docs#authentication)
* [Discussion on the topic "Authorization Code Flow" for mobile applications](http://stackoverflow.com/questions/17427707/whats-the-right-oauth-2-0-flow-for-a-mobile-app)
* [Qt WebView ](http://doc.qt.io/qt-5/qml-qtwebkit-webview.html)

The following approach should be promising:


* Set the redirect URI to `http://localhost`
* Use the [SilicaWebView](https://sailfishos.org/develop/docs/silica/qml-sailfishsilica-silicawebview.html/) to render `client.authorize_url` 
* Implement a handler for the signal `onNavigationRequested`

``` JavaScript
onNavigationRequested: {
    if (request.url !== 'http://localhost') {
        request.action = WebView.AcceptRequest; 
    } else {
        request.action = WebView.IgnoreRequest;
        // extract code parameter from URL here
    }
}
```

