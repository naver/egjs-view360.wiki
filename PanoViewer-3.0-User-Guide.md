# PanoViewer 3.0 (Currently RC)
## Getting Started

**Things to know before you start**
  - By default, WebGL only accepts images from the same origin.
  - If you are using an image from another origin, you must configure CORS on the image server.

**The same origin must match the following:**

>1. Protocol
>2. Host Name
>3. Port

Ref: https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy

### 1. Loading 360-degree photos

If equirectangular 360 degree photos([Ref](https://en.wikipedia.org/wiki/List_of_map_projections)) are ready, then half has already been done.


> [Supported Projection Type](https://github.com/naver/egjs-view360/wiki/Supported-Projection-Type)

You can create an area where the image will be displayed (`div # myPanoViewer`), load the view 360 library, and assign the prepared image URL to the image property of the PanoViewer constructor option.

```html
<!DOCTYPE HTML>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
    #myPanoViewer {
        position: relative; /* Must be relative or absolute.*/
        width: 600px;
        height: 400px;
    }
    </style>
</head>
<body>

<div id="myPanoViewer"></div>
<script src="//naver.github.io/egjs-view360/release/latest/dist/PanoViewer/view360.panoviewer.pkgd.min.js"></script>
<script>
// create PanoViewer with option
var PanoViewer = eg.view360.PanoViewer;
var container = document.getElementById("myPanoViewer");// Area where the image will be displayed(HTMLElement)
	
var panoViewer = new PanoViewer(container, {
	// If projectionType is not specified, the default is "equirectangular".
    image: "/path/to/image/image.jpg" // Specifies an image of the "equirectangular" type.
  }
);
</script>

</body>
</html>
```

#### Go to Example
   - [360 Image (equirectangular)](https://naver.github.io/egjs-view360/examples/equirectangular_image.html)

### 2. Loading a 360-degree video

view360 supports 360 videos as well as 360 images.

The video loading method is similar to the image loading method. The difference is that if you are loading an image, you must assign a value to the image property of the constructor's options, but if you are loading a video, you must specify the video property of the constructor's options.

In the example below, the video tag you want to play is assigned to the video property.

```html
<!DOCTYPE HTML>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
    #myPanoViewer {
        position: relative; /* Must be relative or absolute.*/
        width: 600px;
        height: 400px;
    }
    </style>
</head>
<body>

<div id="myPanoViewer"></div>
<script src="//naver.github.io/egjs-view360/release/latest/dist/PanoViewer/view360.panoviewer.pkgd.min.js"></script>
<!-- Specify the video tag. At this time, display: none is processed so that the video is not displayed as a duplicate. -->
<video id="videoSrc" style="width:100%;height:400px;display:none">
	<source src="../img/PanoViewer/pano.webm" type="video/webm">
	<source src="../img/PanoViewer/pano.mp4" type="video/mp4">
</video>
<script>
// create PanoViewer with option
var PanoViewer = eg.view360.PanoViewer;
var container = document.getElementById("myPanoViewer"); // The area where the video will be displayed (HTMLElement)
var videoTag = document.getElementById("videoSrc");
	
const panoViewer = new PanoViewer(container, {
	// If projectionType is not specified, the default is "equirectangular".
    video: videoTag // Specify an image tag.
  }
);
</script>

</body>
</html>
```

#### Go to Example
   - [360 Video (equirectangular)](https://naver.github.io/egjs-view360/examples/equirectangular_video.html)

## Usage in es5 & es6 environment

### 1. es5

```html
<script src="//naver.github.io/egjs-view360/release/latest/dist/PanoViewer/view360.panoviewer.pkgd.min.js"></script>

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

## Option usage

### 1. Specifying the content type

> [Supported Projection Type](https://github.com/naver/egjs-view360/wiki/Supported-Projection-Type)



**Related Options**

> 1. projectionType
> 2. image
> 3. video

#### Loading Cubestip projection type images

PanoViewer uses a projectionType of the "equirectangular" type by default. To use the "cubestrip" type of projection type, specify the projectionType property in the constructor.

```js
// create PanoViewer with option
var panoViewer = new PanoViewer(
	document.getElementById("myPanoViewer"),
	{
		image: "/path/to/image/image.jpg",
		projectionType: PanoViewer.PROJECTION_TYPE.VERTICAL_CUBESTRIP //or "vertical_cubestrip";
	}
);
```

After initializing panoViewer, you can override the image using the `setImage` method. At this time, projectionType can be optionally specified for the second argument. The default value is PanoViewer.PROJECTION_TYPE.EQUIRECTANGULAR (constant value) or "equirectangular" (string).

```js
panoViewer.setImage("/path/to/image/image.jpg", {
	projectionType: PanoViewer.PROJECTION_TYPE.VERTICAL_CUBESTRIP
});
```

##### Go to Example
  - [360 Image (vertical cubestrip)](https://naver.github.io/egjs-view360/examples/vertialcubestrip_image.html)

#### Loading video by specifying a video URL

The video property of the constructor option (second parameter) allows you to display 360 videos. 

> Note, however, that you can not specify the image and video attributes together.

In our basic example, we have assigned the video tag to the video property.
PanoViewer also supports video `URL` input for your convenience.

Below is an example of passing object information of type `{src, type}` as an array.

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
		/* If you do not specify a projection type, use an equirectangular projectionType.*/
	}
);
```

The video attribute can also be specified in the following form:

```js
// 1. Video Tag
video: videoTag

// 2. Video URL
video: "/path/to/video/video.mp4"

// 3. Array of URL
video: ["/path/to/video/video.mp4", "/path/to/video/video.mkv"]

// 4. Array of {src, type} type
video: [{
			src: "/path/to/video/video.mp4"
			type: "video/mp4"
		}, {
			src: "/path/to/video/video.mkv",
			type: "video/mkv"
		}]
```

> It is recommended that you specify the mime type of your video so that it does not unnecessarily request unsupported videos from your browser.
> 

As with images, it also provides methods for specifying video. 

The first argument of the method supports the same type that can be specified in the video attribute of the constructor. The second argument can optionally specify projectionType, which defaults to PanoViewer.PROJECTION_TYPE.EQUIRECTANGULAR (constant) or "equirectangular" (string).

```js
panoViewer.setVideo("/path/to/image/image.jpg", {
	projectionType: PanoViewer.PROJECTION_TYPE.VERTICAL_CUBESTRIP
});
```

##### Go to Example
  - [360 Video with resource url](https://naver.github.io/egjs-view360/examples/equirectangular_video_url.html)

#### Getting video objects

Provides an interface for accessing video tags (objects) even if you specify a video URL instead of assigning a video tag to the video property.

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
		/* If you do not specify a projection type, use an equirectangular projectionType*/
	}
);
```

You can get information about [Video tag (object)](https://www.w3.org/TR/2011/WD-html5-20110113/video.html) by calling `getVideo()`.

```js
var videoTag = panoViewer.getVideo();

videoTag.play(); // play video!
```



### 2. Changing the View

**Related Options**

> 1. yaw
> 2. pitch
> 3. fov
> 4. yawRange
> 5. pitchRange
> 6. fovRange

To change the field of view, you first need to understand the terms yaw / pitch / fov. In short, you can understand:

  - yaw: left and right (unit is degree)
  - pitch: Upper and lower (in degrees)
  - fov: Viewing angle (in degrees)

Of these, fov is short for field of view. Narrow areas can be seen when fov is narrow, and wide areas can be seen when wide fov is.

This concept is also used for zooming because it is so close to zooming.

#### Specifying the initial angle (yaw / pitch / fov)

If you do not specify an angle for yaw / pitch / fov, it defaults to yaw = 0, pitch = 0, and fov = 65.

If you want to change the initial position to the screen at a certain position among the 360 degrees screen, change the yaw, pitch, and fov values to the desired angle values as shown below.

```js
var PanoViewer = eg.view360.PanoViewer;
var panoViewer = new PanoViewer(
  document.getElementById("myPanoViewer"),
  {
    image: "/path/to/image/image.jpg",
	yaw: 180,
	pitch: 40,
	fov: 30
  }
);
```

Once you specify the initial position, you can also use the functions setYaw, setPitch, and setFov to adjust the angle.

```js
//1. Setting yaw
panoViewer.setYaw(100);

// 2. Setting pitch
panoViewer.setPitch(100);

// 3. Setting fov
panoViewer.setFov(45);

```

##### Go to Example
  - [Setting the initial view](https://naver.github.io/egjs-view360/examples/setting_initial_view.html)

#### Changing your view with animation

You can animate moving at a specified angle for a certain period of time.

```js
// Change the yaw angle (absolute angle) to 30 degrees for one second.
panoViewer.lookAt({yaw: 30}, 1000);
```

`lookAt ()` can change the angle the same as `setYaw ()`, `setPitch ()`, `setFov ()`. However, `lookAt ()` provides the convenience of setting yaw / pitch / fov at once and specifying the time to move.

##### Go to Example
  - [Change direction](https://naver.github.io/egjs-view360/examples/change_direction.html)

#### Restricting movement

> In VR mode, yaw and pitch angle can not be limited.

By specifying yawRange, pitchRange, and fovRange, you can limit the angle of movement.

By default yawRange is from -180 to +180, pitchRange is from -90 to +90 degrees, and fovRange is from 30 to 110 degrees.

If you do not want to cover 360 degrees like a panoramic picture, or if you want to limit the movement to a specific position, you can limit the angle of movement by specifying `yawRange`,` pitchRange`, or `fovRange` in the constructor.

```js
var PanoViewer = eg.view360.PanoViewer;
var container = document.getElementById("myPanoViewer");
var panoViewer = new PanoViewer(container, {
    image: "/path/to/image/image.jpg",
	yawRange: [-144, 144], /* Limit yaw range from -144 degrees to +144 degrees */
	pitchRange: [-31.5, 31.5],/* Limited pitch range from -31.5 degrees to +31.5 degrees */
	fovRange: [30, 63]/* Limited fov range from 30 degrees to 63 degrees */
  }
);
```

##### Go to Example
  - [Constraint angle for partial panorama ](https://naver.github.io/egjs-view360/examples/partial_panorama.html)



### 3. Changing the View by Motion

**Related Options**

> gyroMode

If your device provides a motion sensor (gyro sensor, acceleration sensor), you can change the view using the motion of the device.

#### yawPitch Mode

This is a method to control yaw and pitch using motion of device.

```js
var panoViewer = new PanoViewer(container, {
		image: "/path/to/image/image.jpg",
		gyroMode: "yawPitch"
	});

// Or you can set by method
panoViewer.setGyroMode("yawPitch");
```

The gamma of the device is based on the y-axis, which is reflected in `yaw`, and the rotation value (beta) around the x-axis of the device is reflected in the `pitch`. (See [Device Orientation and Motion](https://developers.google.com/web/fundamentals/native-hardware/device-orientation))

For example, if you rotate the device to the left relative to the y axis, the Viewer rotates the yaw value to the right, which is the opposite direction of the rotation, so you can see the view in the left direction.

#### VR Mode

It controls yaw, pitch and `roll` by using motion of device.

```js
var panoViewer = new PanoViewer(container, {
		image: "/path/to/image/image.jpg",
		gyroMode: "VR"
	});

// Or you can set by method
panoViewer.setGyroMode("VR");
```

The difference from `yawPitch` mode is when the screen is tilted horizontally. The `yawPitch` mode does not change the roll rotation value, so if you rotate the screen horizontally, the image shown will follow the screen rotation of the device. On the other hand, the `VR` mode rotates according to the screen rotation of the device, so the image remains as it is when the screen is rotated horizontally.



#### Motion disable Mode

If you do not want to reflect the motion of the device, you can disable the motion as follows.

```js
var panoViewer = new PanoViewer(container, {
		image: "/path/to/image/image.jpg",
		gyroMode: "none"
	});

// Or you can set by method
panoViewer.setGyroMode("none");
```

### 4. Restrict touch direction

**related option**

> * touchDirection

If you want to disable touch recognition or apply only horizontal or vertical direction. You can use `touchDirection` option.

#### Disabling Touch Recognition
If you want to disable touch recognition, you can set the `touchDirection` option with `PanoViewer.TOUCH_DIRECTION.NONE` value at the constructor.

```js
var panoViewer = new PanoViewer(container, {
    image: "/path/to/image/image.jpg",
    touchDirection: PanoViewer.TOUCH_DIRECTION.NONE
});
```

Or you can use the setter method.

```js
panoViewer.setTouchDirection(PanoViewer.TOUCH_DIRECTION.NONE);
```

#### Enabling Touch Recognition

Touch recognition is enabled by default. You can also define the option for enabling touch recognition explicitly to the constructor.

```js
var panoViewer = new PanoViewer(container, {
    image: "/path/to/image/image.jpg",
    touchDirection: PanoViewer.TOUCH_DIRECTION.ALL
});
```

Or you can use the setter method.

```js
panoViewer.setTouchDirection(PanoViewer.TOUCH_DIRECTION.ALL)
```

#### Constraint Touch Recognition to Selected Direction

You can set constraint for touch recognition by direction. You can choose between horizontal or vertical constraint.
If you want to control only the camera's yaw angle by the gesture, you can use `PanoViewer.TOUCH_DIRECTION.YAW` as a value of `touchDirection` option.

```js
var panoViewer = new PanoViewer(container, {
    image: "path/to/image/image.jpg",
    touchDirection: PanoViewer.TOUCH_DIRECTION.YAW
});
```

Also you can use the setter method.

```js
panoViewer.setTouchDirection(PanoViewer.TOUCH_DIRECTION.YAW);
```

If you want to control only the camera's pitch angle by the gesture, you can use `PanoViewer.TOUCH_DIRECTION.PITCH` as a value of `touchDirection` option.

```js
var panoViewer = new PanoViewer(container, {
    image: "path/to/image/image.jpg",
    touchDirection: PanoViewer.TOUCH_DIRECTION.PITCH
});

// or

panoViewer.setTouchDirection(PanoViewer.TOUCH_DIRECTION.PITCH);
```

## Event / error handling

### 1. Identify when loading status is displayed (using ready event)

The `ready` event is an event that occurs after panoViewer is initialized and all the drawing is ready.

This means that the WebGL texture binding process is finished after the image loads successfully. This is the most time-consuming part of the process, so it's a good idea to show the loading status. If the loading status is displayed, you can turn off the loading status after receiving the `ready` event.

```js
// Show loading status when creating panoViewer

// It occurs when the preparation for drawing is completed.
panoViewer.on("ready", function() {
  // After receiving the ready event, set the loading state to off
});
```

#### Go to Example
  - [Loading indicater](https://naver.github.io/egjs-view360/examples/loading_indicater.html)

### 2. Identify the direction of the current direction update (using the viewChange event)

The viewChange event is an event that occurs when the orientation (yaw / pitch) or view angle (fov) changes.

At this point, it's a good time to figure out what direction you're currently viewing. If you check the yaw value, you can judge how many degrees it is based on the current left and right direction.

```js
viwer.on({
    "viewChange" : function(evt) {
        //Use evt.yaw value to update the direction you are looking at.
	}
});
```

#### Go to Example
  - [Compass](https://naver.github.io/egjs-view360/examples/compass.html)

### 3. Determine when animation stops moving (using the animationEnd event)

Animation is performed when a user causes inertial movement through a strong gesture, or when the user requests the lookAt () method to move the screen for a period of time. The event that occurs at the end of this animation is animationEnd.

```js
viwer.on({
    "animationEnd" : function() {
        // animation ended
    }
});
```

### 4. Resizing (using window.resize event)

If you need to resize the viewer, you should call `updateViewportDimensions ()`.

```js
panoViewer.updateViewportDimensions({width: 300, height: 200});
```

#### Go to Example
  - [Responsive](https://naver.github.io/egjs-view360/examples/responsive.html)


### 5. Handling errors (using the error event)

Raises an error event when an error occurs.

The type and message properties of the error handler's parameter can be used to determine what error occurred.
view360 handles the following errors:

>10: INVALID_DEVICE: Unsupported device
>
>11: NO_WEBGL: WEBGL not supported
>
>12, FAIL_IMAGE_LOAD: Failed to load image/video
>
>13: FAIL_BIND_TEXTURE: Texture binding failed
>
>14: INVALID_RESOURCE: Resource assignment error (only one of image or video must be specified)
>

#### Handling texture binding failure

```js
viwer.on({
    "error" : function(err) {
        // err.type === 13
        // err.message === "failed to bind texture"
});
```

#### Handling rendering context lost

When you create multiple viewer instances, the browser deletes the oldest WebGL context and stops rendering.
PanoViewer responds to this situation and automatically disables user interaction.

However, developers will also need to make UI changes to disabled viewers, so it is necessary to know when the rendering context is lost. This point of view notification is provided through the error event. If the event is an error event caused by rendering context lost, the value of the type property of the event object is 15.

```js
panoViewer.on("error", function(e) {
    if (e.type === 15) { // rendering context lost
        // make UI changes on rendering context lost
    }
});
```

## API Document

 - [API Documentation](https://naver.github.io/egjs-view360/release/3.0.0-rc/doc/)