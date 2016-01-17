# Plan

- add Bitmap
- add Path
- add ParticleSystem
- add Gradient
```javascript
var myGradient = ctx.createLinearGradient(0, 0, 0, 160);
myGradient.addColorStop(0, "#BABABA");
myGradient.addColorStop(1, "#636363");
ctx.fillStyle = myGradient;
ctx.fillRect(10, 10, 200, 100);
```

Renderer:
- add Layer
- switchLayer(index)

Group: 用它实现层级结构
- Children

Replace lable of Point to PointText