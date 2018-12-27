# 컨텐트 타입 지정하기

**관련 옵션**

> 1. projectionType
> 2. image
> 3. video

## Cubestip 프로젝션 타입의 이미지 로딩하기

> [지원가능한 프로젝션 타입](https://github.com/naver/egjs-view360/wiki/Supported-Projection-Type-%7C-%ED%95%9C%EA%B5%AD%EC%96%B4)

PanoViewer 는 기본값으로 "equirectangular" 타입의 projectionType 을 사용합니다. "cubestrip" 형태의 Projection Type을 사용하기 위해서는 생성자에 projectionType 속성을 지정합니다.

```js
// create PanoViewer with option
var panoViewer = new PanoViewer(
	document.getElementById("myPanoViewer"),
	{
		image: "/path/to/image/image.jpg",
		projectionType: PanoViewer.PROJECTION_TYPE.CUBESTRIP // 혹은 "cubestrip";
	}
);
```

panoViewer 초기화 후에는 `setImage`  메소드를 통해 이미지를 재지정 할 수 있습니다. 이때 두 번째 인자에는 projectionType 을 선택적으로 지정할 수 있으며 기본값은 PanoViewer.PROJECTION_TYPE.EQUIRECTANGULAR(상수값) 혹은 "equirectangular"(문자열) 입니다.

```js
panoViewer.setImage("/path/to/image/image.jpg", {
	projectionType: PanoViewer.PROJECTION_TYPE.CUBESTRIP
});
```

### 예제 보러 가기
  - [360 Image (vertical cubestrip)](https://naver.github.io/egjs-view360/examples/panoviewer/projection-type/verticalcubestrip_image.html)

## 비디오 로딩하기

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
panoViewer.setVideo("/path/to/video/video.mp4", {
	projectionType: PanoViewer.PROJECTION_TYPE.CUBESTRIP
});
```

### 예제 보러가기
  - [360 Video with resource url](https://naver.github.io/egjs-view360/examples/panoviewer/projection-type/equirectangular_video_url.html)

## 비디오 객체 얻어오기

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
