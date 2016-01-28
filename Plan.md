# Plan

## Feature
- add Path
- add Particle System
- add Gradient
- add Sprite
- add Bitmap Font
- SVG and WebGL renderer
- Multi Touch
- Renderer layer

gradient demo code:
```javascript
var myGradient = ctx.createLinearGradient(0, 0, 0, 160);
myGradient.addColorStop(0, "#BABABA");
myGradient.addColorStop(1, "#636363");
ctx.fillStyle = myGradient;
ctx.fillRect(10, 10, 200, 100);
```