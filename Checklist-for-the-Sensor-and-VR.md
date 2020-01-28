# Translating In Progress...

# 데모
https://codesandbox.io/s/view360-vr-demo-fiqxh

# 센서 관련 주의사항
## 공통
- **https** 프로토콜을 이용해서 페이지가 제공되어야 디바이스 모션을 사용할 수 있습니다.

## iOS Permission 관련 문제
- 디바이스의 자이로모션은 iOS 12.2부터 기본적으로 비활성화되어있으며, iOS13 이후부터만 스크립트를 통해 활성화될 수 있습니다.

### iOS(12.2~13)
- 사용자에게 설정 -> Safari -> 동작 및 방향 권한을 활성화하도록 가이드합니다.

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
      // Sweet Alert 2를 사용하고 있습니다.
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
- PanoViewer의 `enableSensor()` 메소드를 통해 디바이스모션을 활성화할 수 있습니다.
- ⚠️ 주의하실 점은, 해당 메소드는 사용자의 인터랙션에 의해서만 호출되어야 합니다.
- iOS 13+인지 판정될 경우, 버튼을 포함한 Modal을 화면에 표시한 이후 버튼의 onclick callback을 통해 `enableSensor`를 호출하시는 것을 권장드립니다.

#### [A-Frame](https://aframe.io/)의 예시
![Aframe](https://i.imgur.com/STelg4S.png)
> iOS 13+에서 페이지 로드시 디바이스 모션 활성화를 위한 Modal이 팝업된 모습

- iOS 13+인지 여부는 다음과 같이 판정하실 수 있습니다.
```js
var IS_IOS13_OR_LATER = DeviceMotionEvent && typeof DeviceMotionEvent.requestPermission === "function";
```

## 사용자가 "동작 및 방향" 권한 취소시
- 사용자가 "동작 및 방향" 권한을 취소했을 경우, 이후 `requestPermission`이 추가적인 팝업을 생성하지 않고 항상 "denied"를 리턴하기 때문에, 자이로센서가 해당 페이지 내에서 활성화될 수 없는 문제가 있습니다.
- "동작 및 방향"에 대한 권한 요청을 다시 하기 위해선, 사용자가 iOS에서 브라우저 프로세스를 완전히 종료한 이후에 다시 브라우저를 켜 같은 페이지에 접속해야만 합니다.
- View360에서는 이러한 케이스에 대해 조금이나마 더 쉽게 대처할 수 있도록 하기 위해, 해당 케이스에서 `DEVICE_MOTION_DENIED` 타입의 에러를 
 트리거합니다. 해당 에러를 수신했을 경우, Modal을 띄우거나 하는 방식으로 대처하실 수 있습니다. [API 문서](https://naver.github.io/egjs-view360/release/latest/doc/eg.view360.PanoViewer.ERROR_TYPE.html)를 참조해주세요.
```js
panoViewer.on("error", function(e) {
  if (e.type === eg.PanoViewer.ERROR_TYPE.DEVICE_MOTION_DENIED) {
    alert("자이로센서를 활성화시키기 위해서는 브라우저를 완전히 종료한 이후 다시 접속해주세요.");
  }
});
```

#### iPad OS 13.3 Safari에서 확인된 이슈
- iPad OS 13.3 Safari에서 발생한 이슈로, Safari를 완전히 종료한 이후 landscape orientation인 상태에서로 Safari 브라우저를 켰을 때 orientation을 제대로 계산하지 못해 올바르지 않은 방향을 보는 경우가 있습니다.
- 이는 Safari 브라우저의 버그로, 사용자가 페이지를 새로고침하거나 VR 모드 진입(fullscreen)이후 해제하면 제대로 orientation이 계산되어 정상화됩니다.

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