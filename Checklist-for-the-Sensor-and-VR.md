# Demo
https://codesandbox.io/s/view360-vr-demo-fiqxh

# Checklist for the gyro sensor
## Common
- You should use **https** protocol to serve a page to enable device motion.

## iOS Permission
- From iOS 12.2, device motion is disabled by default and can be enabled programmatically only after iOS13+

### iOS(12.2~13)
- You should guide user to enable device motion like the below picture.

<img width="200" alt="iOS12.2" src="https://i.imgur.com/0HIlqo5.png" />

```js
const iOSVersion = (() => {
  if (/iP(hone|od|ad)/.test(navigator.platform)) {
    var v = navigator.appVersion.match(/OS (\d+)_(\d+)_?(\d+)?/);
    return [parseInt(v[1], 10), parseInt(v[2], 10), parseInt(v[3] || 0, 10)];
  }
})();

// For iOS 12.2 ~ 13
if (iOSVersion && iOSVersion[0] === 12 && iOSVersion[1] >= 2) {
  PanoViewer.isGyroSensorAvailable(available => {
    if (!available) {
      // I'm using Sweet Alert 2 here.
      Swal.fire({
        title: "Please enable the Motion Sensor! (iOS12.2~13)",
        icon: "warning",
        text: "This website requires a permission for your device sensor.",
        html: `
        <div style="text-align: left;">
          <div>
            1. Open <img src="https://developer.apple.com/design/human-interface-guidelines/ios/images/icons/app_icons/Settings_2x.png" width="20" /> <b>Settings</b>
          </div>
          <div>
            2. Select <img src="https://km.support.apple.com/resources/sites/APPLE/content/live/IMAGES/0/IM26/en_US/safari-240.png" width="20" /> <b>Safari</b>
          </div>
          <div>
            3. Enable <b>Motion & Orientation Access</b>
          </div>
          <div>4. Reload the page</div>
        </div>
        `
      });
    }
  });
}
```

### iOS(13+)
- You can query user to enable device motion by calling `enableSensor()` method of PanoViewer instance.
  - ⚠️ Caution: That method must be called by user interaction.
- On iOS 13+, we recommend you to put a modal on a screen to ask user to enable deivce motion or not, then use button callback to query motion sensor.
- See [Demo](https://codesandbox.io/s/view360-vr-demo-fiqxh) for detailed implementation. (Enter page with iOS13+ device)

![iOS13 Modal Example](https://i.imgur.com/FTlaeTd.png)

- You can check whether iOS 13+ or not like below.
```js
var IS_IOS13_OR_LATER = DeviceMotionEvent && typeof DeviceMotionEvent.requestPermission === "function";
```

## If the user denies "Device and Orientation" permission
- If the user denies "Device and Orientation" permission, `DeviceMotionEvent.requestPermission` put additional popup no longer and always return "denied". That means, device motion can be enabled on that page no more.
- To query "Device and Orientation" again, there're few ways to do that, but the most promising way is to ask the user to terminate the browser completely and reopen the page.

#### Issue on iPad OS 13.3
- One issue that reported on iPad OS 13.3, is that if the user terminates browser process and reopens the page again, the `screen.orientation` value returns the wrong value so the view with device motion can be distorted.
- To remedy this, entering fullscreen then immediately exiting works, or calling methods that block UI thread also works.
- So, the following code or putting an alert() or prompt() after enabling the sensor can work with a slight visual defect.
```js
document.documentElement.webkitRequestFullscreen();
setTimeout(function() {
  document.webkitExitFullscreen();
});
```

# Checklist for the VR feature
## iOS related
### iOS 13+
- View360 includes whether device motion is enabled before entering VR.
- If you don't include permission check before entering VR, `enterVR()` will pop up a native dialog to ask the user whether to permit device motion.
- And as that popup is in asynchronous context, `enterVR()` will fail, which means users have to press enter VR button again.

### After entering VR
#### Fullscreen
- iOS Safari doesn't support [Fullscreen API](https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API) regardless of browser.
- As fullscreen API is required feature to render VR, it's almost impossible in iOS to render VR contents properly.
- So, you can try to connect the native iOS app with the same service if you have any, or you can try PWA.

#### Polyfill related
- There's an issue that WebVR / WebXR polyfill's back button of Cardboard UI doesn't work on iOS.
- You can disable that option, and use a custom layer on top of the canvas with the back button that calls `exitVR`.

## WebXR API & WebVR API
- View360 supports both WebVR API 1.1 and WebXR API.
- View360 prefers WebXR API over WebVR. That means if you've added WebXR polyfill to your site and the user is using a browser with native WebVR API like Oculus browser, your contents can't be shown properly as native WebVR API is ignored.
- So, you should test whether WebVR API exists before adding WebXR polyfill.
```js
if (typeof navigator.getVRDisplays !== "function") {
  new WebXRPolyfill();
}
```

### Known issues
- If you're using [WebVR Polyfill](https://github.com/immersive-web/webvr-polyfill), canvas size can be changed after entering/exiting VR on iOS.
  - You can try [WebXR Polyfill](https://github.com/immersive-web/webxr-polyfill) instead.
  - You can try adding the following style.
```css
/* Assume that "panoviewer" is id of wrapper element */
#panoviewer canvas {
    width: 100% !important;
    height: 100% !important;
}
```

- If you're using [WebVR Polyfill](https://github.com/immersive-web/webvr-polyfill), VR only work when it's the mobile mode in iPad13+.
- If you're using [WebXR Polyfill](https://github.com/immersive-web/webxr-polyfill), VR only work when it's the desktop mode in iPad13+ with WebXR polyfill's `allowCardboardOnDesktop: true` option.
- When the user enters VR with the device facing sky or ground, PanoViewer can face a direction other than the front.