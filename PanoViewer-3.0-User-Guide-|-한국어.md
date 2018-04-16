# PanoViewer (RC 버전)
## 기본 사용법

**사전 지식**
  - WebGL 은 기본적으로 `동일한 출처(Origin)`의  이미지만 허용합니다.
  - 만약 `다른 출처(Origin)`이미지를 사용하는 경우 이미지 제공 서버에서 CORS 설정을 해주어야 합니다.

**출처(Origin) 동일의 기준**

> 1. 프로토콜
> 2. 호스트 명
> 3. 포트

참고: https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy

### 1. 사진 로딩하기

Equirectangular 형태의 360도 사진([참고](https://en.wikipedia.org/wiki/List_of_map_projections))이 준비되었다면 이미 절반은 진행한 것입니다. 

> [지원가능한 프로젝션 타입](https://github.com/naver/egjs-view360/wiki/Supported-Projection-Type-%7C-%ED%95%9C%EA%B5%AD%EC%96%B4)

이미지가 보여질 영역(`div#myPanoViewer`)를 만들어 두고, view360 라이브러리를 로드한 후 PanoViewer 에 준비된 이미지 URL 을 옵션의 image 속성에 지정하면 끝입니다.

```html
<!DOCTYPE HTML>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
    #myPanoViewer {
      position: relative; /* 반드시 relative 혹은absolute 를 지정합니다.*/
      width: 600px;
      height: 400px;
    }
    </style>
</head>
<body>

<div id="myPanoViewer"></div>
<script src="//naver.github.io/egjs-view360/release/3.0.0-rc/dist/PanoViewer/view360.panoviewer.pkgd.min.js"></script>
<script>
// create PanoViewer with option
var PanoViewer = eg.view360.PanoViewer;
var container = document.getElementById("myPanoViewer");// 이미지가 표시될 영역(HTMLElement)
	
var panoViewer = new PanoViewer(container, {
            // projectionType 을 지정하지 않는 경우 기본값은 "equirectangular" 이다.
            image: "/path/to/image/image.jpg" // "equirectangular" 타입의 이미지를 지정한다.
      }
);
</script>

</body>
</html>
```

#### 예제 보러 가기
  - [360 Image (equirectangular)](https://naver.github.io/egjs-view360/examples/equirectangular_image.html)

### 2. 비디오 로딩하기

view360 은 360 이미지 뿐만 아니라 360 동영상도 지원합니다.

비디오 로딩 방법은 이미지 로딩하는 방법과 유사합니다. 다른 점은 이미지를 로딩하는 경우 생성자의 옵션 중 `image` 속성에 값을 지정하는 대신 비디오를 로딩하는 경우 생성자의 옵션중 `video` 속성을 지정해야 합니다.

아래 예제에서는 재생하고자하는 비디오 태그를 video 속성에 지정한 예입니다.

```html
<!DOCTYPE HTML>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
    #myPanoViewer {
      position: relative; /* 반드시 relative 혹은absolute 를 지정합니다.*/
      width: 600px;
      height: 400px;
    }
    </style>
</head>
<body>

<div id="myPanoViewer"></div>
<script src="//naver.github.io/egjs-view360/release/3.0.0-rc/dist/PanoViewer/view360.panoviewer.pkgd.min.js"></script>
<!-- video 태그를 지정한다. 이때 video 가 중복으로 보여지지 않도록 display:none 처리한다. -->
<video id="videoSrc" style="width:100%;height:400px;display:none">
	<source src="../img/PanoViewer/pano.webm" type="video/webm">
	<source src="../img/PanoViewer/pano.mp4" type="video/mp4">
</video>
<script>
// create PanoViewer with option
var PanoViewer = eg.view360.PanoViewer;
var container = document.getElementById("myPanoViewer"); // 비디오가 표시될 영역(HTMLElement)
var videoTag = document.getElementById("videoSrc");
	
const panoViewer = new PanoViewer(container, {
            // projectionType 을 지정하지 않는 경우 기본값은 "equirectangular" 이다.
            video: videoTag // 이미지 태그를 지정한다.
      }
);
</script>

</body>
</html>
```

#### 예제 보러 가기
  - [360 Video (equirectangular)](https://naver.github.io/egjs-view360/examples/equirectangular_video.html)



## es5 & es6 환경에서 사용법

### 1. es5

```html
<script src="//naver.github.io/egjs-view360/release/3.0.0-rc/dist/PanoViewer/view360.panoviewer.pkgd.min.js"></script>

<script>
	// Use global namespace
	var PanoViewer = eg.view360.PanoViewer;
	
	// create PanoViewer with option
	var panoViewer = new PanoViewer(
	  document.getElementById("myPanoViewer"),
	  {
		image: "/path/to/image/image.jpg"
	  }
	);
</script>
```
### 2. es6

```js
import {PanoViewer} from "@egjs/view360"
	
// create PanoViewer with option
const panoViewer = new PanoViewer(
  document.getElementById("myPanoViewer"),
  {
	image: "/path/to/image/image.jpg"
  }
);
```



## 주요 옵션 사용법

### 1. 컨텐트 타입 지정하기

> [지원가능한 프로젝션 타입](https://github.com/naver/egjs-view360/wiki/Supported-Projection-Type-%7C-%ED%95%9C%EA%B5%AD%EC%96%B4)



**관련 옵션**

> 1. projectionType
> 2. image
> 3. video

#### Cubestip 프로젝션 타입의 이미지 로딩하기

PanoViewer 는 기본값으로 "equirectangular" 타입의 projectionType 을 사용합니다. "cubestrip" 형태의 Projection Type을 사용하기 위해서는 생성자에 projectionType 속성을 지정합니다.

```js
// create PanoViewer with option
var panoViewer = new PanoViewer(
	document.getElementById("myPanoViewer"),
	{
		image: "/path/to/image/image.jpg",
		projectionType: PanoViewer.PROJECTION_TYPE.VERTICAL_CUBESTRIP // 혹은 "vertical_cubestrip";
	}
);
```

panoViewer 초기화 후에는 `setImage`  메소드를 통해 이미지를 재지정 할 수 있습니다. 이때 두 번째 인자에는 projectionType 을 옵셔널하게 지정할 수 있으며 기본값은 PanoViewer.PROJECTION_TYPE.EQUIRECTANGULAR(상수값) 혹은 "equirectangular"(문자열) 입니다.

```js
panoViewer.setImage("/path/to/image/image.jpg", {
	projectionType: PanoViewer.PROJECTION_TYPE.VERTICAL_CUBESTRIP
});
```

##### 예제 보러 가기
  - [360 Image (vertical cubestrip)](https://naver.github.io/egjs-view360/examples/vertialcubestrip_image.html)

#### video URL 을 지정하여 비디오 로딩하기

생성자 옵션(2번째 파라미터)의 video 속성을 통해 360 video 를 보여줄 수 있습니다. 

> 단, image 속성과 video 속성을 함께 지정하는 것은 허용하지 않습니다.

기본예제에서는 video 속성에 video 태그를 지정하였습니다.
PanoViewer 는 사용자 편의를 위해 비디오 `URL` 을 입력하는 방식도 지원합니다.

아래에는 `{src, type}` 형태의 객체 정보를 배열로 전달한 예 입니다.

```js
// create PanoViewer with option
var panoViewer = new PanoViewer(
	document.getElementById("myPanoViewer"),{
		video: [{
			src: "/path/to/video/video.mp4"
			type: "video/mp4"
		}, {
			src: "/path/to/video/video.mkv",
			type: "video/mkv"
		}]
		/* projection 타입을 지정하지 않은 경우 equirectangular 형태의 projectionType 을 사용한다.*/
	}
);
```

video 속성은 다음과 같은 형식를 모두 지원합니다.

```js
// 1. 비디오 태그 
video: videoTag

// 2. 비디오 URL 
video: "/path/to/video/video.mp4"

// 3. 비디오 URL 배열
video: ["/path/to/video/video.mp4", "/path/to/video/video.mkv"]

// 4. {src, type} 형태의 Object 배열 (추천)
video: [{
	src: "/path/to/video/video.mp4"
	type: "video/mp4"
}, {
	src: "/path/to/video/video.mkv",
	type: "video/mkv"
}]
```

> 브라우저에서 미지원 동영상을 불필요하게 요청하지 않도록 동영상의 마임타입 을 지정하는 것을 권고합니다.
> 

이미지와 마찬가지로 비디오를 지정하는 메소드도 제공합니다. 메소드의 첫번째 인자는 생성자의 video 속성에서 지정 가능한 형태를 동일하게 지원합니다. 두번째 인자에서는 옵셔널하게 projectionType 을 지정할 수 있으며 기본값은 PanoViewer.PROJECTION_TYPE.EQUIRECTANGULAR(상수) 혹은 "equirectangular"(문자열) 입니다. 

```js
panoViewer.setVideo("/path/to/image/image.jpg", {
	projectionType: PanoViewer.PROJECTION_TYPE.VERTICAL_CUBESTRIP
});
```

##### 예제 보러가기
  - [360 Video with resource url](https://naver.github.io/egjs-view360/examples/equirectangular_video_url.html)

#### 비디오 객체 얻어오기

video 속성에 비디오 tag를 지정하는 대신 비디오 URL 을 지정한 경우에도 비디오태그(객체)를 접근할 수 있는 인터페이스를 제공합니다.

```js
// create PanoViewer with option
var panoViewer = new PanoViewer(
	document.getElementById("myPanoViewer"),
	{
		video: [{
			src: "/path/to/video/video.mp4"
			type: "video/mp4"
		}, {
			src: "/path/to/video/video.mkv",
			type: "video/mkv"
		}]
		/* projection 타입을 지정하지 않은 경우 equirectangular 형태의 projectionType 을 사용한다.*/
	}
);
```

getVideo() 를 호출하면 [비디오 태그(객체)](https://www.w3.org/TR/2011/WD-html5-20110113/video.html)정보를 구할 수 있습니다.

```js
var videoTag = panoViewer.getVideo();
videoTag.play();
```



### 2. 시야(View) 변경 하기

**관련 옵션**

> 1. yaw
> 2. pitch
> 3. fov

시야 변경을 위해서는 먼저 yaw/pitch/fov 의 용어를 이해할 필요가 있습니다. 간단히 설명하면 다음과 같이 이해할 수 있습니다.

  - yaw: 좌우 (단위는 도(degree))
  - pitch: 상하 (단위는 도)
  - fov: 시야각도 (단위는 도)

이 중 fov 는 field of view 의 줄임말로 화각(시야각)을 의미합니다. fov 가 좁으면 좁은 영역을 볼 수 있게 되고 fov 이 넓으면 넓은 영역을 볼 수 있게 됩니다. 

이 개념은 확대 축소와도 일맥상통하므로 확대/축소를 위한 용도로 사용합니다.

#### 초기 각도(yaw/pitch/fov) 지정하기

yaw/pitch/fov의  각도를 지정하지 않은 경우 yaw = 0, pitch = 0, fov = 65 의 기본값으로 설정됩니다.

만약 360도 화면 중 특정 위치의 화면으로 초기 위치를 변경하고 싶은 경우 아래와 같이 yaw, pitch, fov 값을 원하는 각도 값으로 변경합니다.

```js
var PanoViewer = eg.view360.PanoViewer;
var panoViewer = new PanoViewer(
      document.getElementById("myPanoViewer"), // 이미지가 표시될 영역(HTMLElement)
      {
            // projectionType 을 지정하지 않는 경우 기본값은 "equirectangular" 이다.
            image: "/path/to/image/image.jpg", // "equirectangular" 타입의 이미지를 지정한다.
            yaw: 180,
            pitch: 40,
            fov: 30 /* 기본값은 65, 기본 값보다 더 확대해서 보려는 의도이다.*/
      }
);
```

한번 초기 위치를 지정한 이후에는 setYaw, setPitch, setFov 와 같은 함수를 이용해 각도를 조절할 수도 있습니다.

```js
//1. yaw 변경
panoViewer.setYaw(100);

// 2. pitch 변경
panoViewer.setPitch(100);

// 3. fov 변경
panoViewer.setFov(45);

```

##### 예제 보러가기
  - [Setting the initial view](https://naver.github.io/egjs-view360/examples/setting_initial_view.html)


#### 애니메이션으로 시야 변경하기

일정 시간 동안 지정된 각도로 움직이는 애니메이션 효과를 줄 수 있습니다.

```js
// 1초 동안 yaw 각도를 (절대각도) 30도로 변경합니다.
panoViewer.lookAt({yaw: 30}, 1000);
```

`lookAt()` 은 `setYaw()`, `setPitch()`, `setFov()` 와 동일하게 각도를 변경할 수 있습니다. 하지만 `lookAt()`은 yaw/pitch/fov 를 한번에 설정하고, 움직일(애니메이션) 시간을 지정할 수 있는 편의성을 제공합니다.

##### 예제 보러가기
  - [Change direction](https://naver.github.io/egjs-view360/examples/change_direction.html)

#### 시야/움직임 각도 제한하기

> 단, VR 모드인 경우 yaw, pitch 각도를 제한할 수 없습니다.

yawRange, pitchRange, fovRange 를 지정함으로서  움직이는 각도(시야)를 제한할 수 있습니다.

기본적으로 yawRange 는 -180 도 부터 +180, pitchRange 는 -90 도에서 +90도, 그리고 fovRange 는 30도 부터 110도로 지정되어 있습니다.

파노라마 사진과 같이 360도를 커버하는 이미지가 아닌 경우 혹은 특정 위치로 움직임을 제한하고 싶은 경우 생성자에서 `yawRange`, `pitchRange`, `fovRange` 값을 지정하여 움직임 각도를 제한할 수 있습니다.

```js
var PanoViewer = eg.view360.PanoViewer;
var panoViewer = new PanoViewer(
  document.getElementById("myPanoViewer"), // 이미지가 표시될 영역(HTMLElement)
  {
    // projectionType 을 지정하지 않는 경우 기본값은 "equirectangular" 이다.
      image: "/path/to/image/image.jpg", // "equirectangular" 타입의 이미지를 지정한다.
      yawRange: [-144, 144], /* -144 도에서 +144 도 범위로 yaw 범위 제한 */
      pitchRange: [-31.5, 31.5],/* -31.5 도에서 +31.5 도 범위로 pitch 범위 제한 */
      fovRange: [30, 63]/* 30 도에서 63 도 범위로 fov 범위 제한 */
  }
);
```

##### 예제 보러가기
  - [Constraint angle for partial panorama ](https://naver.github.io/egjs-view360/examples/partial_panorama.html)




### 3. 움직임에 의한 시야 변경 방식 바꾸기

**관련 옵션**

> - gyroMode

단말이 움직임 감지 센서(자이로 센서, 가속도 센서)를 제공하는 경우 단말의 움직임을 이용하여 시야(View)를 변경할 수 있습니다.

#### yawPitch 모드

기기의 움직임을 이용해  yaw (기기의 y축 회전) 와 pitch (기기의 x축 회전)를 제어하는 방식입니다.

```js
var panoViewer = new PanoViewer(container, {
            image: "/path/to/image/image.jpg",
            gyroMode: "yawPitch"
      }
);

// 혹은 다음과 같이 변경할 수 있습니다.
panoViewer.setGyroMode("yawPitch");
```

기기의 y축을 기준으로 한 회전 값(gamma)을 yaw, 기기의 x축을 기준으로 한 회전 값(beta) 을 pitch 에 반영합니다. ([기기 방향 및 모션](https://developers.google.com/web/fundamentals/native-hardware/device-orientation) 참고)

예를 들어 기기를 y 축을 기준으로 왼쪽 방향으로 회전 시키면 뷰어는 왼쪽 방향에 있는 시야를 볼 수 있도록 yaw 값을 회전 방향에 역방향인 오른쪽으로 회전 시킵니다.

#### VR 모드

기기의 움직임을 이용해 yaw, pitch 그리고 roll 까지 제어하는 방식입니다.

```js
var panoViewer = new PanoViewer(container, {
            image: "/path/to/image/image.jpg",
            gyroMode: "VR"
      }
);

// 혹은 다음과 같이 변경할 수 있습니다.
panoViewer.setGyroMode("VR");
```

`yawPitch` 모드와는 차이는 화면을 가로로 기울였을때 두드러집니다. `yawPitch` 모드는 roll 회전 값을 변경 하지 않기 때문에 화면을 가로로 돌린 경우 보여지는 영상이 기기의 화면 회전을 그대로 따라갑니다. 반면 `VR` 모드는 기기의 화면 회전에 따라 roll 회전하기 때문에 화면을 가로로 돌리더라도 영상은 그대로 유지됩니다.

#### 움직임 무효화

기기의 움직임을 반영하고 싶지 않은 경우 다음과 같이 움직임을 무효화할 수 있습니다.

```js
var panoViewer = new PanoViewer(container, {
            image: "/path/to/image/image.jpg",
    		gyroMode: "none"
      }
);

// 혹은 다음과 같이 변경할 수 있습니다.
panoViewer.setGyroMode("none");
```



### 4. 터치 방향 컨트롤하기

**관련 옵션**

> * touchDirection

때로는 터치를 비활성화 하거나 특정 방향에 대한 터치를 동작시키고 싶지 않을 수 있습니다. 이를 컨트롤 하기 위해 `touchDirection` 속성을 제공합니다.

#### 터치 비활성화

터치를 비활성화 하고자 하는 경우`touchDirection` 을 다음과 같이 지정합니다.

```js
var panoViewer = new PanoViewer(container, {
    image: "/path/to/image/image.jpg",
    touchDirection: PanoViewer.TOUCH_DIRECTION.NONE
});
```

혹은 다음과 같이 메소드를 통해 동적으로 변경할 수 있습니다.

```js
panoViewer.setTouchDirection(PanoViewer.TOUCH_DIRECTION.NONE);
```

#### 터치 활성화

터치는 기본적으로 활성화 되어 있습니다. 만약 터치를 명시적으로 활성화 하고 싶은 경우 다음과 같이 `touchDirection` 을 지정합니다.

```js
var panoViewer = new PanoViewer(container, {
    image: "/path/to/image/image.jpg",
    touchDirection: PanoViewer.TOUCH_DIRECTION.ALL
});
```

혹은 다음과 같이 메소드를 통해 동적으로 변경할 수 있습니다.

```js
panoViewer.setTouchDirection(PanoViewer.TOUCH_DIRECTION.ALL)
```

#### 특정 방향만 활성화 하기

특정 방향만 터치를 활성화하고 싶은 경우가 있습니다. 

스크롤 컴포넌트나 캐러셀 컴포넌트와 결합하여 사용하는 경우입니다. 예를 들어 상하 스크롤  컴포넌트 위의 PanoViewer 에서  상하 스와이프 제스쳐를 취하면 PanoViewer 의 상하 시선 이동을 유발합니다.

따라서 상하 스와이프 제스쳐에 의해 뷰어의 상하 시선이동을 하지 않고 좌우 방향만 허용하고자 하는 경우 다음과 같이 `touchDirection`을 지정합니다.

```js
var panoViewer = new PanoViewer(container, {
    image: "path/to/image/image.jpg",
    touchDirection: PanoViewer.TOUCH_DIRECTION.YAW
});
```

혹은 다음과 같이 메소드를 통해 동적으로 변경할 수 있습니다.

```js
panoViewer.setTouchDirection(PanoViewer.TOUCH_DIRECTION.YAW);
```

터치를 이용해 상하 시선 이동만 허용하고자 하는 경우 `touchDirection`을 다음과 같이 지정합니다.

```js
var panoViewer = new PanoViewer(container, {
    image: "path/to/image/image.jpg",
    touchDirection: PanoViewer.TOUCH_DIRECTION.PITCH
});

// or

panoViewer.setTouchDirection(PanoViewer.TOUCH_DIRECTION.PITCH);
```




## 이벤트/에러 핸들링

### 1. 로딩 상태 표시 시점 파악하기 (ready 이벤트 이용)

`ready` 이벤트는 panoViewer 의 인스턴스 생성 후 모든 그리기 준비가 완료된 상황에서 발생하는 이벤트입니다.

이미지가 정상적으로 로드된 후 WebGL 텍스쳐 바인딩 과정까지 끝났음을 의미합니다. 이 과정은 전 과정에서 가장 오랜 시간이 걸리는 구간이기 때문에 로딩 상태를 표시하는 것이 좋습니다. 만약 로딩 상태를 표시한 경우라면 `ready` 이벤트를 받은 후 로딩 상태를 끄면 됩니다.

```js
// panoViewer 인스턴스 생성 시점에 로딩 상태 표시한 후

// 그릴 준비가 완료되면 발생한다.
panoViewer.on("ready", function() {
	// ready 이벤트를 받은 후 로딩 상태를 해지
});
```

#### 예제 보러가기
  - [Loading indicater](https://naver.github.io/egjs-view360/examples/loading_indicater.html)

### 2. 현재 보고 있는 방향 갱신 시점 파악하기 (viewChange 이벤트 이용)

viewChange 이벤트는 바라보고 있는 방향(yaw/pitch)이나 화각(fov)이 변경되었을때 발생하는 이벤트입니다.

이 시점에는 현재 어떤 방향을 보고 있는지 판단하기 좋은 시점입니다. yaw 값을 체크하면 현재 좌우 방향을 기준으로 몇 도에 해당하는지를 판단할 수 있습니다.

```js
viwer.on({
	"viewChange" : function(evt) {
		//evt.yaw 값을 이용해 보고 있는 방향을 갱신한다.
	}
});
```

#### 예제 보러가기
  - [Compass](https://naver.github.io/egjs-view360/examples/compass.html)

### 3. 애니메이션 움직임이 멈춘 시점 파악하기 (animationEnd 이벤트 이용)

사용자가 강한 제스처를 통해 관성 움직임을  유발한 경우나 lookAt() 메소드를 통해 일정 시간동안 화면을 이동하라고 요청한 경우 애니메이션이 수행됩니다. 이 애니메이션이 종료된 시점에 발생하는 이벤트가 animationEnd 입니다.

```js
viwer.on({
	"animationEnd" : function() {
		// animation ended
	}
});
```

### 4. 리사이즈 대응하기 (window.resize 이벤트 이용)

뷰어 크기 변경이 필요한 경우 `updateViewportDimensions()`을 호출해 주어야 합니다.

```js
panoViewer.updateViewportDimensions();
```

#### 예제 보러가기
  - [Responsive](https://naver.github.io/egjs-view360/examples/responsive.html)


### 5. 에러 처리하기 (error 이벤트 이용)

에러 발생 시 error 이벤트를 발생시킵니다.

에러 핸들러의 파라미터의 type 속성과 message 속성을 보면 어떤 에러가 발생했는지 판단할 수 있습니다.
view360 은 다음과 같은 에러를 핸들링합니다.

>10: INVALID_DEVICE: 미지원 기기
>
>11: NO_WEBGL: WEBGL 미지원
>
>12, FAIL_IMAGE_LOAD: 이미지/비디오 로드 실패
>
>13: FAIL_BIND_TEXTURE: 텍스쳐 바인딩 실패
>
>14: INVALID_RESOURCE: 리소스 지정 오류 (image 혹은 video 중 하나만 지정되어야 함)
>
>15: RENDERING_CONTEXT_LOST: WebGL 컨텍스트 해지

#### 텍스처 바인딩 오류 시점 파악하기

```js
viwer.on({
      "error" : function(err) {
            // err.type === 13
            // err.message === "failed to bind texture"
      }
});
```

#### rendering context lost 오류 시점 파악하기

다수의 인스턴스를 생성하다보면 브라우저가 가장 오래된 WebGL 컨텍스트를 삭제하고 렌더링을 중지합니다. PanoViewer 는 이 상황에 대응하여 자동으로 사용자 인터렉션 비활성화 작업을 하는 작업을 수행합니다.

하지만 개발자 또한 비활성화된 뷰어에 대해 UI변경작업을 해야하기 때문에 강제로 렌더링 컨텍스트가 회수되는 시점을 알아야할 필요가 있습니다.  이 시점알림은 error 이벤트를 통해 제공됩니다. rendering context lost 로 인한 에러 이벤트일 경우 이벤트 객체의 type 프러퍼티의 값이 15 입니다.

```js
panoViewer.on("error", function(e) {
	if (e.type === 15) { // rendering context lost 발생
		// 비활성화 대응 작업 
	}
});
```

## API 문서

 - [API 문서](https://naver.github.io/egjs-view360/release/3.0.0-rc/doc/)