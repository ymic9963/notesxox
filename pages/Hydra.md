##  Weird Rotating Multi-coloured Light Thing
- ```
  voronoi(5,0.3,5).color(20,13,120,0).mult(osc(13,0.5,5)) .modulateRepeat(osc(10), 3.0, 3.0, 0.5, 0.5).modulateRotate(gradient([1,2,4]).kaleid(50),10,100).add(noise(10, 0.1),0.5).out()
  ```
- ## Red Static
- ```
  src(o0).modulateRepeat(osc(10), 3.0, 3.0, 0.5, 0.5).color(1,0,0).out(o0)
  ```
- ## Share a Screen
- ```
  s0.initScreen()
  src(s0).colorama(0.6).out(o0)
  ```
- ## Cool Pixelated Share Screen
- ```
  s0.initScreen()
  src(s0).colorama(0.7).pixelate(1500,15).thresh(0.6,0.1).out(o0)
  ```