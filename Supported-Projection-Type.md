## Supported Projection Type

### Equirectangular Projection

It is the most commonly used format with the name Equirectangular and is the most commonly available format when shooting with a 360 degree camera.

![](https://i.imgur.com/YDkOm9y.jpeg)

#### Pros
  - You can use the image obtained from the 360 camera as a texture without processing it. Thus, without the image processing of the backend, 360 viewers can be applied only with components

#### Cons
  - Since the image near the pole point is larger than the actual size, the image capacity is unnecessarily increased.

### CubeMap

![](https://i.imgur.com/zNquW2T.png)

Unlike the square method, the cube method has many different implementations and there is no standard.

PanoViewer currently supports the following types of CubeStrip (right-hand screen shot).
![](https://i.imgur.com/ebn2kLB.png)

#### Pros
  - Because there is no need to stretch at unnecessarily low densities (right -> left), higher resolution images can be provided at the same capacity.

#### Cons
  - You need to convert the image to a cubemap.
  - There is no standard.