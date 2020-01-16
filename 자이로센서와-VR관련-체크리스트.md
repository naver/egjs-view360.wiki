# 센서 관련 주의사항
## iOS Permission 관련 문제
- 디바이스의 자이로모션은 iOS 12.2부터 기본적으로 비활성화되어있으며, iOS13 이후부터만 스크립트를 통해 활성화될 수 있습니다.
### iOS(<13)
- 사용자에게 설정 -> Safari -> Motion & Orientation Access를 활성화하도록 가이드합니다.

### iOS(13+)
- 버튼 + Modal

#### TODO
+ 취소되었을 경우 관련 설명
+ Modal 설정 관련 설명
+ iOS 12관련 설명 추가

# VR 관련 주의사항
## iOS 관련 주의사항
### 자이로센서 관련 주의사항 (iOS 13+)
- View360의 경우 `enterVR()`을 호출 시 DeviceMotion이벤트의 Permission이 주어져있는지 체크하는 로직이 포함되어있습니다.
- 만일 디바이스모션의 Permission을 기존에 체크하지 않았을 경우 `enterVR()` 호출 시점에 디바이스 모션을 허락할지에 대한 네이티브 팝업창이 뜨고, 사용자가 이를 허락하면 VR 모드에 진입할 수 있습니다.

### VR 진입 후의 주의사항
모바일 iOS의 경우 브라우저와 무관하게 [Fullscreen API](https://developer.mozilla.org/ko/docs/Web/Guide/DOM/Using_full_screen_mode)를 지원하지 않습니다.
이와 관련해서 가장 큰 문제는 주소창이 가려지지 않는 것으로, 이 때문에 iOS에서는 원만하게 VR 콘텐츠를 감상하는 것이 어렵습니다.
동일한 서비스를 제공하는 네이티브 앱이 존재할 경우 이로 연결하거나, PWA를 시도해볼 수 있습니다.

## WebXR API & WebVR API
- View360의 경우 WebVR API 1.1 및 WebXR API의 스펙을 둘 다 지원합니다.
- VR에서 핵심적으로 사용되는 `enterVR`함수의 경우 WebXR API를 WebVR API보다 우선합니다. 즉, Oculus browser와 같이 네이티브 WebVR API가 존재하는 브라우저에서 WebXR 폴리필을 추가할 경우 WebVR API를 사용할 수 없게 되어 문제가 발생할 수 있습니다. 때문에, WebXR 폴리필을 사용하기 전에, WebVR API가 존재하는지 테스트해보는 것이 좋습니다.
```js
if (typeof navigator.getVRDisplays === "function") {
  new WebXRPolyfill();
}
```