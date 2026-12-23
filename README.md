# Contour Ocean

An animated contour line drawing of ocean waves, with controls for its look. Waves roll in, wrap around the land in ripples and fade out at the shore.

**[Open the live app](https://gkuglen.github.io/ocean-contours/)**

## Controls

- **Direction:** waves from the left, top, right or bottom
- **Depth to horizon:** 0 to 10
- **Horizon height:** Top (no sky), High, Normal or Low
- **Foreground landmass:** None, Right Point, Center Point or Left Point
- Ripples around land, wave height, number of lines, line weight, speed, colors and land finish

## Run it

Download or clone this repository and open `index.html` in a browser. There is nothing to install or build.

## Use it as a web page background

1. Set the look you want in the app.
2. Choose **Download HTML** or **Copy code**.
3. Add the code to your page. It fills the page by default. To fill one section instead, change `TARGET` from `'page'` to a selector such as `'#hero'`.

You can also save the drawing as a looping video, a PNG or an SVG.

The app loads its font from Google Fonts, and video export loads [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) from jsDelivr, so those two need an internet connection.
