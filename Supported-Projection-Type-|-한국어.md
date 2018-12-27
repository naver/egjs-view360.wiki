# 지원 가능한 컨텐츠의 Projection Type

view360 은 총 세 가지 Type 을 지원합니다.

```js
const PROJECTION_TYPE = {
	EQUIRECTANGULAR: "equirectangular",
	CUBEMAP: "cubemap",
	CUBESTRIP: "cubestrip",
	PANORAMA: "panorama",
	STEREOSCOPIC_EQUI: "stereoequi"
};
```
Reference: [PanoViewer.PROJECTION_TYPE](https://naver.github.io/egjs-view360/release/latest/doc/eg.view360.PanoViewer.PROJECTION_TYPE.html)

## 1. EQUIRECTANGUALR

[Equirectangular Projection](https://wiki.panotools.org/Projections#Equirectangular_projection) 포맷으로 제작된 컨텐츠를 보여줍니다.

예제 - [Equirectangular Image](https://naver.github.io/egjs-view360/examples/panoviewer/projection-type/equirectangular_image.html)

## 2. CUBEMAP

[Cubic Projection](https://wiki.panotools.org/Projections#Cubic_projection) 포맷으로 제작된 컨텐츠를 보여준다는 점에서 CUBESTRIP 과 동일합니다.

> Cubemap 설정과 관련한 자세한 내용은 [Customizing Cubemap](https://github.com/naver/egjs-view360/wiki/Customizing-Cubemap-%7C-%ED%95%9C%EA%B5%AD%EC%96%B4) 를 참고해 주세요.

### 이런 경우에 사용하세요

다음에 해당하는 것이 하나라도 있는 경우 CUBEMAP 사용을 해야합니다.

**1. 매우 큰 cubemap 이미지를 사용하는 경우**
  - 텍스쳐 크기는 제한 되어있습니다. 특히 모바일 환경의 경우 일반적으로 하나의 텍스쳐 당 4096 x 4096 으로 제한됩니다.
  - CUBEMAP 타입은 canvas 를 이용해 그 사용 가능한 크기를 6 배로 늘렸습니다.
  - 매우 큰 cubemap 이미지를 사용하는 경우 CUBEMAP 을 사용합니다.
    - CUBESTRIP 은 모바일의 경우 4096 x 4096 의 크기 까지만 지원합니다.
    - 이 보다 더 큰 경우 CUBEMAP 을 사용합니다.

**2. 육면체를 위한 개별 이미지를 사용하는 경우**

  - 육면체를 구성하는 6장의 이미지가 각각 개별 파일인 경우 CUBEMAP 을 사용합니다.

```js
{
	projectionType: "cubemap",
	image: [ 
		'../static_assets/sample_right.jpg', 
		'../static_assets/sample_left.jpg',
		'../static_assets/sample_top.jpg', 
		'../static_assets/sample_bottom.jpg', 
		'../static_assets/sample_back.jpg',
		'../static_assets/sample_front.jpg' 
	]
}

```

**3. 3x2 레이아웃이 아닌 경우**

  - 한 장의 육면체를 구성하는 6개의 이미지를 배치하기 위해 다음과 같은 레이아웃을 사용한 경우 CUBEMAP 을 사용합니다.
    - 1x6, 2x3, 3x2, 6x1  

![image](https://user-images.githubusercontent.com/3255471/43570251-d21a8066-9674-11e8-9f40-a00c6e44530f.png)

예제 - [Customized Cubemap](https://naver.github.io/egjs-view360/examples/panoviewer/projection-type/verticalcubestrip_image.html)

## 3. CUBESTRIP

[Cubic Projection](https://wiki.panotools.org/Projections#Cubic_projection) 포맷으로 제작된 컨텐츠를 보여준다는 점에서 CUBEMAP 과 동일합니다.

> Cubemap 설정과 관련한 자세한 내용은 [Customizing Cubemap](https://github.com/naver/egjs-view360/wiki/Customizing-Cubemap-%7C-%ED%95%9C%EA%B5%AD%EC%96%B4) 를 참고해 주세요.

### 이런 경우에 사용하세요

**1. 좀더 빠른 렌더링이 필요한 경우(예: 비디오를 재생하는 경우)**
  - CUBESTRIP 은 CANVAS 를 거치지 않고 렌더링하기 때문에 CUBEMAP 타입보다 더 빠른 성능을 보여줍니다.

![](https://user-images.githubusercontent.com/3255471/43388184-6acd80d2-9423-11e8-8831-26319d75cfd4.png)

**2. YouTube EAC 포맷을 사용하는 경우**
  - [EAC 포맷](https://blog.google/products/google-ar-vr/bringing-pixels-front-and-center-vr-video/)은 기존 Cubic Projection 을 개선한 좀더 효율적인 포맷입니다.

![](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/SaturationComparison.max-1000x1000.png)
  - Reference: https://blog.google/products/google-ar-vr/bringing-pixels-front-and-center-vr-video/
  - 그러나 변형된 형태이기 때문에 기존 CUBEMAP 과 동일한 형태로 처리하는 경우 왜곡이 발생합니다.
  - EAC 포맷을 사용하는 경우 CUBESTRIP 을 사용합니다.

예제 - [Youtube - EAC Format](https://naver.github.io/egjs-view360/examples/panoviewer/projection-type/youtube.html)

## 4. PANORAMA

스마트폰에서 촬영된 파노라마 사진을 보여지기 위한 타입입니다. 스마트 폰의 기본 사진 촬영앱을 이용해 촬영한 사진을 360도 컨텐츠처럼 볼 수 있게 합니다. Equirectangular 나 Cubemap 콘텐트 대비 콘텐트의 확보가 훨씬 용이하다는 장점이 있습니다.

다음은 파노라마 사진의 예시입니다.

![image](https://user-images.githubusercontent.com/3255471/50475463-32371e80-0a08-11e9-99d3-1d1f78e4c890.png)

사진의 가로, 세로 비율 (가로 / 세로) 이 6 이상인 경우 '360도 범위'를 커버하며, 6 보다 작은 경우 커버하는 각도는 360 도 에서 비례적으로 작아집니다.

예제 - [Smartphone Panorama](https://naver.github.io/egjs-view360/examples/panoviewer/projection-type/panorama_image.html)


## 5. STEREOSCOPIC_EQUI

특수 장비를 통한 입체 영상을 보여주기 위한 Equirectangular 포맷입니다. 2 개의 Equirectangular 이미지가 위 & 아래로 합쳐진 형태의 이미지 포맷입니다. 각각의 이미지는 왼쪽 눈 혹은 오른쪽 눈에 대응되는 영상으로 약간의 시차를 두어 촬영됩니다.

다음은 Stereoscopic Equirectangular 타입의 사진의 예입니다.

![image](https://naver.github.io/egjs-view360/examples/panoviewer/projection-type/img/stereoequi.png)

예제 - [Stereoscopic Equirectangular](https://naver.github.io/egjs-view360/examples/panoviewer/projection-type/stereoequi.html)