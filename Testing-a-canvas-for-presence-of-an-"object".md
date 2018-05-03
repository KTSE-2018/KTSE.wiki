## Tl;dr
To find the colour of a given pixel in a canvas, use `Array.prototype.slice.call(player._ctx.getImageData(x, y, width, height).data)` which will return a one-dimensional array of the colour values (e.g. [255, 0, 0, 255] for one red pixel, [255, 0, 0, 255, 255, 0, 0, 255] for two neighbouring red pixels, etc).

## Full Explanation
If you know the colour properties of the object you want to test for the presence of, then you can use the `getImageData` method to test for its presence in a defined location of a canvas. `getImageData` will return 3 pieces of information: data, width and height. You are most interested in the data property, which is a "typed array" with 4 pieces of colour data per pixel that you analyse: RGB-D (red, green, blue, depth ). To get this data, the method takes four arguments: x-location, y-location, width, and height of the area you want to look at: `getImageData(x, y, w, h).data`. 

So, to get the single pixel data at location (0, 0), you would need: `ctx.getImageData(0, 0, 1, 1)` where ctx is the canvas context (in full, this would be `document.getElementById("myCanvasName").getContext("2d")`). This will return a typed array of something like this: `Uint8ClampedArray(4)[0, 0, 0 , 0]`. For our project, we wanted to find out the colour data of where we believe we are initialising the red square, which starts at location (343, 500). We could check the RGBD properties of the entire 50x50 square but this will result in a one-dimensional array with 50x50x4 = 10,000 elements! So, we can just check the top-left pixel of the square: `ctx.getImageData(343, 500, 1, 1)` which should result in `Uint8ClampedArray(4)[255, 0, 0 , 255]`

However, as this is a "typed array" (hence the `Uint8ClampedArray` prefix) and not a "normal array", we need to convert it so that we can test the value of the data. We do this by using Array's `slice` method, so we use the following to get the required data:

**`Array.prototype.slice.call(player._ctx.getImageData(343, 500, 1, 1).data)`**

## The Test
```javascript
  it('should have a red pixel on the canvas on load', function() {
    // Arrange
    // Action
    player.draw(player)
    ctx_array = Array.prototype.slice.call(player._ctx.getImageData(343, 500, 1, 1).data)
    // Assert
    chai.expect(ctx_array).to.eql([255,0,0,255])
  });
```