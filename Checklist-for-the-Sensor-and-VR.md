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
- One issue that reported on iPad OS 13.3, is that if the user terminates browser process and reopens the page again, the `screen.orientation` value returns the wrong value so gyro value 
- To remedy this, entering fullscreen then immediately exiting works, or calling methods that block UI thread also works.
- So, the following code or putting an alert() or prompt() can work with a slight visual defect.

# VR 관련 주의사항
## iOS 관련 주의사항
### 자이로센서 관련 주의사항 (iOS 13+)
- View360의 경우 `enterVR()`을 호출 시 DeviceMotion이벤트의 Permission이 주어져있는지 체크하는 로직이 포함되어있습니다.
- 만일 디바이스모션의 Permission을 기존에 체크하지 않았을 경우 `enterVR()` 호출 시점에 디바이스 모션을 허락할지에 대한 네이티브 팝업창이 뜨고, 사용자가 이를 허락하면 VR 모드에 진입할 수 있습니다.

### VR 진입 후의 주의사항
- 모바일 iOS의 경우 브라우저와 무관하게 [Fullscreen API](https://developer.mozilla.org/ko/docs/Web/Guide/DOM/Using_full_screen_mode)를 지원하지 않습니다.
- 때문에 주소창에 의해 콘텐츠의 일부가 가려질 수 있으며, 이 때문에 iOS에서는 원만하게 VR 콘텐츠를 감상하는 것이 어렵습니다.
- 동일한 서비스를 제공하는 네이티브 앱이 존재할 경우 이로 연결하거나, PWA를 시도해볼 수 있습니다.

## WebXR API & WebVR API
- View360의 경우 WebVR API 1.1 및 WebXR API의 스펙을 둘 다 지원합니다.
- View360은 WebXR API를 WebVR API보다 우선합니다. 즉, Oculus browser와 같이 네이티브 WebVR API가 존재하는 브라우저에서 WebXR 폴리필을 추가할 경우 WebVR API를 사용할 수 없게 되어 문제가 발생할 수 있습니다. 때문에, WebXR 폴리필을 사용하기 전에, WebVR API가 존재하는지 테스트해보는 것이 좋습니다.
```js
if (typeof navigator.getVRDisplays !== "function") {
  new WebXRPolyfill();
}
```

### 알려진 이슈들
- [WebVR Polyfill](https://github.com/immersive-web/webvr-polyfill)을 이용하실 경우, iOS에서 VR모드 진입/해제시 캔버스의 크기가 변경될 수 있습니다.
  - [WebXR Polyfill](https://github.com/immersive-web/webxr-polyfill)로 변경하시면 해결하실 수 있습니다.
  - WebVR Polyfill을 사용하셔야 하는 경우, PanoViewer를 생성하신 엘리먼트를 대상으로 다음과 같은 스타일을 추가해주시면 해결하실 수 있습니다.
```css
/* "panoviewer"가 엘리먼트의 id라고 가정합니다. */
#panoviewer canvas {
    width: 100% !important;
    height: 100% !important;
}
```

- [WebVR Polyfill](https://github.com/immersive-web/webvr-polyfill) 사용시 iPad13+에서 "모바일 웹 사이트 요청"시에만 VR모드에 진입 가능합니다.
- [WebXR Polyfill](https://github.com/immersive-web/webxr-polyfill) 사용시 iPad13+에서 `allowCardboardOnDesktop: true` 옵션을 활성화하고, "데스크탑 웹 사이트 요청"시에만 VR모드에 진입 가능합니다.
- 기기를 하늘을 향하게 하거나, 바닥을 향한 상태에서 VR모드에 진입할 경우 초기에 향하는 방향이 잘못될 수 있습니다.