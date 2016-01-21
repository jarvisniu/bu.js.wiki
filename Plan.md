# Plan

## Feature
- add Path
- add Particle System
- add Gradient
- add Sprite
- add Bitmap Font
- SVG and WebGL renderer
- Multi Touch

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

Replace lable of Point to PointText

用插件（观察者模式）的方式改写如下：
- AABB 包围盒
- Center Point 中点、重点、垂点等
- Vertex Label 顶点标签
这样就可以在需要的时候加入这些附加组件，而不用在不需要的时候去强制计算其值。