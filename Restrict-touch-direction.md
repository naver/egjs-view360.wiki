**related option**

> * touchDirection

If you want to disable touch recognition or apply only horizontal or vertical direction. You can use `touchDirection` option.

## Disabling Touch Recognition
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

## Enabling Touch Recognition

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

## Constraint Touch Recognition to Selected Direction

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
