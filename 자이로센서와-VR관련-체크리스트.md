# 센서 관련 주의사항
## iOS Permission 관련 문제
- 디바이스의 자이로모션은 iOS 12.2부터 기본적으로 비활성화되어있으며, iOS13 이후부터만 스크립트를 통해 활성화될 수 있습니다.
### iOS(<13)
- 사용자에게 설정 -> Safari -> Motion & Orientation Access를 활성화하도록 가이드합니다.

### iOS(13+)
- View360의 경우 `enterVR()`을 호출 시 DeviceMotion이벤트의 Permission이 주어져있는지 체크하는 로직이 포함되어있습니다.
- 만일 디바이스모션의 Permission을 기존에 체크하지 않았을 경우 `enterVR()` 호출 시점에 디바이스 모션을 허락할지에 대한 네이티브 팝업창이 뜨고, 사용자가 이를 허락하면 VR 모드에 진입할 수 있습니다.

#### TODO
+ 취소되었을 경우 관련 설명
+ Modal 설정 관련 설명
+ iOS 12관련 설명 추가
