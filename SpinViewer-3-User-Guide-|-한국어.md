# 시작하기

## 소개

물체 주위를 회전하여 촬영한 이미지들을 모은 `스프라이트 이미지` 를 사용자의 터치 이동 방향(좌 / 우) 에 따라 각 이미지들을 순차적으로 보여주는 컴포넌트입니다.


| Sprite Image | Result |
|--------------|--------|
| <img src="https://user-images.githubusercontent.com/3255471/43700157-96ea4cea-998c-11e8-91a2-33bba597623e.jpg" width="300px"> | ![](https://raw.githubusercontent.com/naver/egjs-view360/master/demo/assets/img/basic_spinview_thumb.gif) |

## 예제 링크

[SpinViewer 예제](https://naver.github.io/egjs-view360/examples/spinviewer/spinviewer_basic_example.html)

## 브라우저 지원 범위

|Internet Explorer|Chrome|Firefox|Safari|iOS|Android|
|---|---|---|---|---|---|
|9+|Latest|Latest|Latest|7+|2.3+(except 3.x)|

## 의존성

|[egjs-component](http://github.com/naver/egjs-component)|[egjs-axes](http://github.com/naver/egjs-axes)|
|----|----|
|2.0.0+|2.1.0+|

## 기본 사용법

### 초기화

#### HTML

```html
<!-- 이미지 표시 영역 지정 --> 
<div id="product-360"></div>
```

#### Script

```js
var el = document.getElementById("product-360");

// import 하여 사용하는 경우 eg.view360.SpinViewer 대신 import 명(예. SpinViewer)을 사용합니다.
var viewer = new eg.view360.SpinViewer(el, {
  imageUrl: "/img/bag360.jpg",/* required */
  rowCount: 24 /* required */
});
```

## 매개변수

### imageUrl `required`
* type: String

스프라이트 이미지의 url 을 지정합니다.

### rowCount `required`
* type: Number
* default: 1

스프라이트 이미지는 그리드 형태로 구성될 수 있기 때문에 row, col 갯수를 지정합니다.

값이 1인 경우에는 예외적으로 생략할 수 있습니다.

### colCount `required`
* type: Number
* default: 1

스프라이트 이미지는 그리드 형태로 구성될 수 있기 때문에 row, col 갯수를 지정합니다.

값이 1인 경우에는 예외적으로 생략할 수 있습니다.

### width `optional`
* type: Number | String
* default: auto

이미지 표시 영역의 너비를 지정합니다. 

### height `optional`
* type: Number | String
* default: auto

이미지 표시 영역의 높이를 지정합니다.
> % 를 지정한 경우 containing block 의 높이를 기준으로 합니다. 

### autoHeight `optional`
* type: Boolean
* default: true

원본 이미지 비율에 맞게 이미지 영역의 높이를 자동으로 설정할지 여부를 지정합니다. true 는 높이 자동 지정, false  는 height 에 지정된 높이 사용

### colRow `optional`
* type: [Number, Number]
* default: [0, 0]

스프라이트 이미지 중 몇 번째 column, row 해당하는 이미지를 보여줄지를 지정합니다.

### scale `optional`
* type: Number
* default: 1

scale 값은 움직임에 대한 가중치입니다. scale 은 미리 지정된 움직임에 scale 값이 곱해져서 위치값이 계산됩니다. scale 값이 커질 수록 움직이는 거리가 늘어나므로 움직임의 속도가 빨라집니다.

## 메소드

### setScale

scale 을 조정할 수 있는 함수입니다.

`parameter`
  - scale: Number - 움직임 배율

```js
viewer.setScale(2);// 2배 더 많이 움직입니다.
```

### spinBy

현재 회전 각도를 기준으로 지정된 각도(angle)만큼 일정 시간동안(duration) 회전합니다.

`parameter`

  - angle: Number - 회전 각도 (default: 0)
  - param: Object
    - duration: Number - 회전할 시간 - 밀리세컨드 단위  (default: 400ms)

```js
viewer.spinBy(720, {duration: 500});
```
> 제약 조건: 컴포넌트가 로드 완료된 후("load" 이벤트 발생 후)에 사용할 수 있습니다.

### spinTo

지정된 각도(angle)로 일정 시간동안(duration) 회전합니다.

`parameter`

  - angle: Number - 회전 각도 (default: 0)
  - param: Object
    - duration: Number - 회전할 시간 - 밀리세컨드 단위  (default: 400ms)


```js
viewer.spinTo(720, {duration: 500});
```
> 제약 조건: 컴포넌트가 로드 완료된 후("load" 이벤트 발생 후)에 사용할 수 있습니다.


## 이벤트
### load

컴포넌트 로딩이 완료되면 발생하는 이벤트
* parameter 
  - target: 이미지 적용 대상 엘리먼트
  - bgElement: target 의 자식으로 생성된 이미지 엘리먼트

```js
viewer.on("load", function(event) {
  // 로드 완료 시 후 처리
  console.log("load event fired - e.target", e.target, "e.bgElement", e.bgElement);
  this.spinBy({angle: 360, duration: 300});
});
```

### imageError
* parameter
  - imageUrl: 사용자가 지정한 이미지 URL

컴포넌트 로딩 실패 시 발생하는 이벤트

```js
viewer.on("imageError", function(e) {
  // 실패 처리, 예. 해당 div 에 대체 이미지를 적용
  console.log(e.imageUrl);
});
```

### change

* parameter
  - colRow : [Number, Number] - 선택된 이미지의 col, row
  - frameIndex: Number - frameIndex 는 col, row 를 기반으로 Z 방향으로 순차적으로 붙여지는 index 값
  - angle: Number - 0 ~ 359 범위의 각도로 현재 내부적으로 유지하고 있는 각도
    - 주의사항: 실제 상품의 이미지에서 보여지는 각도와 일치한다고 가정하지 않도록 주의합니다.

사용자 Interaction 에 의해 이미지 인덱스가 변경되었을때 발생하는 이벤트

```js
viewer.on("change", function(event) {
  console.log(event.frameIndex, event.colRow, event.angle);   // event.colRow = [0, 4] event.frameIndex = 4, event.angle = 30
});
```
