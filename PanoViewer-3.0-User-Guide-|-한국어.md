# PanoViewer (RC 버전)
## 시작하기

시작 전 알아두어야 할 것
  - WebGL 은 기본적으로 `동일한 출처(Origin)`의  이미지만 허용합니다.
  - 만약 `다른 출처(Origin)`이미지를 사용하는 경우 이미지 제공 서버에서 CORS 설정을 해주어야 합니다.

출처(Origin) 동일의 기준

  1. 프로토콜
  2. 호스트명
  3. 포트

참고: https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy

### 360도 사진 로딩하기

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
	
panoViewer.resume();
</script>

</body>
</html>
```

이때 반드시 resume() 메소드를 호출해야 Viewer 영역에 표시된다는 점을 유의해 주세요.

#### 예제 보러 가기
  - [360 Image (equirectangular)](https://naver.github.io/egjs-view360/examples/equirectangular_image.html)

### 360도 비디오 로딩하기

view360 은 360 이미지 뿐만 아니라 360 동영상도 지원합니다.

비디오 로딩 방법은 이미지 로딩하는 방법과 유사합니다. 다른 점은 이미지를 로딩하는 경우 생성자의 옵션 중 image 속성에 값을 지정해야하지만 비디오를 로딩하는 경우 생성자의 옵션중 video 속성을 지정해야 합니다.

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
	
panoViewer.resume();//반드시 호출해야 진행된다.
</script>

</body>
</html>
```

#### 예제 보러 가기
  - [360 Video (equirectangular)](https://naver.github.io/egjs-view360/examples/equirectangular_video.html)

## es5 & es6 환경에서 사용법

### es5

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
	panoViewer.resume();
</script>
```
### es6

```js
import {PanoViewer} from "@egjs/view360"
	
// create PanoViewer with option
const panoViewer = new PanoViewer(
  document.getElementById("myPanoViewer"),
  {
	image: "/path/to/image/image.jpg"
  }
);
panoViewer.resume();
```

## 사용 사례

### 컨텐트 타입 지정하기

> [지원가능한 프로젝션 타입](https://github.com/naver/egjs-view360/wiki/Supported-Projection-Type-%7C-%ED%95%9C%EA%B5%AD%EC%96%B4)

#### Cubestip 프로젝션 타입의 이미지 로딩하기

PanoViewer 는 기본값으로 "equirectangular" 타입의 projectionType 을 사용합니다. "cubestrip" 형태의 Projection Type을 사용하기 위해서는 생성자에 projectionType 속성을 지정합니다.

```js
// create PanoViewer with option
var panoViewer = new PanoViewer(
	document.getElementById("myPanoViewer"),
	{
		image: "/path/to/image/image.jpg",
		projectionType: PanoViewer.ProjectionType.VERTICAL_CUBESTRIP // 혹은 "vertical_cubestrip";
	}
);
panoViewer.resume();
```

panoViewer 초기화 후에는 `setImage`  메소드를 통해 이미지를 재지정 할 수 있습니다. 이때 두 번째 인자에는 projectionType 을 옵셔널하게 지정할 수 있으며 기본값은 PanoViewer.ProjectionType.EQUIRECTANGULAR(상수값) 혹은 "equirectangular"(문자열) 입니다.

```js
panoViewer.setImage("/path/to/image/image.jpg", {
	projectionType: PanoViewer.ProjectionType.VERTICAL_CUBESTRIP
});
```

##### 예제 보러 가기
  - [360 Image (vertical cubestrip)](https://naver.github.io/egjs-view360/examples/vertialcubestrip_image.html)

#### video URL 을 지정하여 비디오 로딩하기

생성자 옵션(2번째 파라미터)의 video 속성을 통해 360 video 를 보여줄 수 있습니다. (단, image 속성과 video 속성을 함께 지정하는 것은 허용하지 않습니다.)

기본예제에서는 video 속성에 video 태그를 지정하였습니다.
PanoViewer 는 사용자 편의를 위해 비디오 URL 을 입력하는 방식도 지원합니다.

아래에는 `{src, type}` 형태의 객체 정보를 배열로 전달한 예 입니다.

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
panoViewer.resume();
```

video 속성은 다음과 같은 형태로 지정도 가능합니다.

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

이미지와 마찬가지로 비디오를 지정하는 메소드도 제공합니다. 메소드의 첫번째 인자는 생성자의 video 속성에서 지정 가능한 형태를 동일하게 지원합니다. 두번째 인자에서는 옵셔널하게 projectionType 을 지정할 수 있으며 기본값은 PanoViewer.ProjectionType.EQUIRECTANGULAR(상수) 혹은 "equirectangular"(문자열) 입니다. 

```js
panoViewer.setVideo("/path/to/image/image.jpg", {
	projectionType: PanoViewer.ProjectionType.VERTICAL_CUBESTRIP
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
panoViewer.resume();
```

getVideo() 를 호출하면 [비디오 태그(객체)](https://www.w3.org/TR/2011/WD-html5-20110113/video.html)정보를 구할 수 있습니다.

```js
var videoTag = panoViewer.getVideo();
videoTag.play();
```

### 시야(View) 변경 하기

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

`lookAt()` 은 `setYaw()`, `setPitch()`, `setFov()` 와 동일하게 각도를 변경할 수 있습니다. 하지만 `lookAt()`은 yaw/pitch/fov 를 한번에 설정하고, 움직일 할 시간을 지정할 수 있는 편의성을 제공합니다.

##### 예제 보러가기
  - [Change direction](https://naver.github.io/egjs-view360/examples/change_direction.html)

#### 움직임 제한하기

yawRange, pitchRange, fovRange 를 지정함으로서  움직이는 각도를 제한할 수 있습니다.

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

## 이벤트/에러 핸들링

### 로딩 상태 표시 시점 파악하기 (resume 이벤트 이용)

resume 이벤트는 panoViewer 의 resume() 메소드를 호출 후 모든 그리기 준비가 완료된 상황에서 발생하는 이벤트입니다.

이미지가 정상적으로 로드된 후 WebGL 텍스쳐 바인딩 과정까지 끝났음을 의미합니다. 이 과정은 전 과정에서 가장 오랜 시간이 걸리는 구간이기 때문에 로딩 상태를 표시하는 것이 좋습니다. 만약 로딩 상태를 표시한 경우라면 resume 이벤트를 받은 후 로딩 상태를 끄면 됩니다.

```js
// 그릴 준비가 완료되면 발생한다.
panoViewer.on("resume", function() {
  // resume 이벤트를 받은 후 로딩 상태를 해지
});

//resume 호출 시점에 로딩 상태 표시한 후
panoViewer.resume();
```

#### 예제 보러가기
  - [Loading indicater](https://naver.github.io/egjs-view360/examples/loading_indicater.html)

### 리소스 해지 시점 파악하기 (suspend 이벤트 이용)

destroy() 혹은 suspend() 메소드를 호출할 때 발생하는 이벤트입니다.
사용자가 `suspend()` 메소드를 호출하면 WebGL 컨텍스트를 삭제하고 렌더링을 중지합니다. 더불어 사용자 상호작용을 차단합니다.

이 이벤트는 사용자가 suspend() 함수를 호출한 시점에 발생하기 때문에 이벤트로서의 필요성은 크지 않습니다. 현재 suspend 이벤트는 resume 과의 상대적인 시점을 이벤트로서 관리할 수 있게 하기 위한 용도로 제공하고 있습니다.

panoViewer.on("suspend", function() {
  // suspend 됨
});

// suspend 요청
panoViewer.suspend();

### 현재 보고 있는 방향 갱신 시점 파악하기 (viewChange 이벤트 이용)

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

### 이미지 로드 시점을 파악하기 (contentLoaded 이벤트 이용)

contentLoaded 는 이미지 혹은 비디오가 로드된 시점에 발생하는 이벤트입니다. 

비디오는 다음 경우에 `contentLoaded` 이벤트를 발생합니다.
  - 비디오가 현재 프레임을 그릴 수 있는 상태(HAVE_CURRENT_DATA)가 된 경우
  - 혹은 비디오에서 loadeddata 이벤트가 발생한 경우

```js
viwer.on({
    "contentLoaded" : function(evt) {
        // evt.content 비디오 객체(HTMLVideoElement) 혹은 이미지 객체(Image)
		// evt.isVideo 비디오인지 여부
		// evt.projectionType 컨텐츠의 ProjectionType
    }
});
```

### 애니메이션 움직임이 멈춘 시점 파악하기 (animationEnd 이벤트 이용)

사용자가 강한 제스처를 통해 관성 움직임을  유발한 경우나 lookAt() 메소드를 통해 일정 시간동안 화면을 이동하라고 요청한 경우 애니메이션이 수행됩니다. 이 애니메이션이 종료된 시점에 발생하는 이벤트가 animationEnd 입니다.

```js
viwer.on({
    "animationEnd" : function() {
        // animation ended
    }
});
```

### 리사이즈 대응하기 (window.resize 이벤트 이용)

뷰어 크기 변경이 필요한 경우 `updateViewportDimensions()`을 호출해 주어야 합니다.

```js
panoViewer.updateViewportDimensions();
```

#### 예제 보러가기
  - [Responsive](https://naver.github.io/egjs-view360/examples/responsive.html)


### 에러 처리하기 (error 이벤트 이용)

에러 발생 시 error 이벤트를 발생시킵니다.

에러 핸들러의 파라미터의 type 속성과 message 속성을 보면 어떤 에러가 발생했는지 판단할 수 있습니다.
view360 은 다음과 같은 에러를 핸들링합니다.

>10: INVALID_DEVICE: 미지원 기기
11: NO_WEBGL: WEBGL 미지원
12, FAIL_IMAGE_LOAD: 이미지/비디오 로드 실패
13: FAIL_BIND_TEXTURE: 텍스쳐 바인딩 실패
14: INVALID_RESOURCE: 리소스 지정 오류 (image 혹은 video 중 하나만 지정되어야 함)

```js
viwer.on({
      "error" : function(err) {
            // err.type === 13
            // err.message === "failed to bind texture"
      }
});
```

## API 문서

 - [API 문서](https://naver.github.io/egjs-view360/release/3.0.0-rc/doc/)