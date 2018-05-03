For sprites to be drawn on a screen and animated, JavaScript can take a _spritesheet_ (a large image file with all frames of a character, for example - stationary, moving, etc) and as long as the spritesheet is appropriately proportioned, it can conveniently cycle through each frame. We'll use this coin as an example. What's important to note is the dimensions of this sprite sheet: it's 440px (pixels) in length and 40 pixels in height.

![this](http://www.williammalone.com/articles/create-html5-canvas-javascript-sprite-animation/images/coin-sprite-animation-sprite-sheet.png)

Given that there's _ten_ frames of animation (or ten sprites) for this coin, we can deduce that each frame is 44px x 40px. This is important for later when we want to implement it in our code. 

On to the actual coding part! I'll use our `player.js` as an example (check the `chris_sprite_experiment` branch as it's likely that sprites may be refactored into their own class in the future). First, we'll need to store our image in a variable:
```
this._sprite = new Image(); // creates a new instance of an image and stores in a variable
this._sprite.src = '../img/coin.png'; // the source of the image. Note that this can be external from where the project is hosted (so an image from the internet)
```
Following that, there is an absolute sleuth of variables to keep in mind and it's important to know their purpose:
```
this._sprite_x = 0;
```
The width where you want to 'start' drawing from. To make this more clear: if we are content with our coin starting at the first frame, we set this to 0. if we want to set it to start from the 2nd frame, given that each frame is **44** pixels wide, you would set this to **44** instead.
```
this._sprite_y = 0;
```
The height where you want to start drawing from. as our spritesheet's frames are all one after the other horizontally, this can remain at 0.
```
this._spriteWidth = 44;
```
The width of each frame.
```
this._spriteHeight = 40;
```
The length of each frame.

With all of this done, our constructor should now look something like this.
```
    function Player() {
      this._canvas = document.getElementById("myCanvas");
      this._ctx = this._canvas.getContext("2d");
      this._x = this._canvas.width/2;
      this._y = this._canvas.height - 50;
      this._acc = 5;
      
      this._sprite = new Image();
      this._sprite.src = '../img/coin.png';
      this._sprite_x = 44;
      this._sprite_y = 0;
      this._spriteWidth = 44;
      this._spriteHeight = 40;

      this._squareWidth = 50;
      this._rightPressed = false;
      this._leftPressed = false;
      this._upPressed = false;
      this._downPressed = false;
    }
```

With all of _that_ set up, we can now refactor drawSquare (not entirely accurate anymore but whatever) to make the magic happen:
```
Player.prototype.drawSquare = function() {
  this._ctx.beginPath();
  this._ctx.drawImage(this._sprite, this._sprite_x, this._sprite_y, this._spriteWidth, this._spriteHeight, this._x, this._y, this._spriteWidth, this._spriteHeight);
  this._ctx.closePath();
  }
```
As you can see, the arguments required for `drawImage` are rather verbose. In order using pseudo code/English, they are: this._ctx.drawImage (
1) sprite to use, 
2) width to start drawing from on the spritesheet,
3) height to start drawing from on the spritesheet,
4) width of an individual sprite,
5) height of an individual sprite,
6) width to start drawing the sprite on the canvas,
7) height to start drawing the sprite on the canvas,
8) width of the drawn sprite (in case you want to enlargen it),
9) height of the drawn sprite (in case you want to enlargen it)

)

https://www.youtube.com/watch?v=aXtxWL3Xr-A (watch from about 3 minutes if you want an audio explanation of the above)