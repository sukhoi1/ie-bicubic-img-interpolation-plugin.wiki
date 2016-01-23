# IE bicubic high resolution img interpolation rendering ( IE and Firefox high resolution image rendering issue )

Here is the list of related pixelation questions:

* High Resolution Image IE Browser Rendering / [Example 1](http://stackoverflow.com/questions/10108615/high-resolution-image-ie-browser-rendering)
* Image scaling causes poor quality in firefox/internet explorer but not chrome / [Example 2](http://stackoverflow.com/questions/9945363/image-scaling-causes-poor-quality-in-firefox-internet-explorer-but-not-chrome)
* The awful Internet Explorer Image renderengine / [Example 3](https://social.technet.microsoft.com/Forums/ie/en-US/e800cbaf-a539-43ba-b5f9-1d29fe709ddc/the-awful-internet-explorer-image-renderengine?forum=ieitprocurrentver)

![Chrome img rendering versus IE (pixelation issue)](http://i.stack.imgur.com/i6Q3v.png)

## [Demo](https://rawgit.com/Lygin/ie-bicubic-img-interpolation-plugin/master/index.html) (the issue is reproduced in all versions of IE/Edge browsers)

![Image example 2](http://social.technet.microsoft.com/Forums/getfile/506590)

Unfortunately there is no simple css fix for IE since the following **filter ** has been dropped for IE10+ browsers:
>  img { -ms-interpolation-mode: bicubic; } css does not work for IE9 and greater.

All these issue can be fixed via javascript

**Official documentation:**
* Explorer: https://msdn.microsoft.com/en-us/library/aa752712(v=vs.85).aspx
> The IHTMLCurrentStyle4::msInterpolationMode property is obsolete as of Windows Internet Explorer 9. Do not use.
* Firefox: https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering

Comparing Explorer and firefox: http://help.dottoro.com/lcasdhhx.php

## Using javascript and canvas to fix the image rendering issue

## [Demo](https://rawgit.com/Lygin/ie-bicubic-img-interpolation-plugin/master/index.html) (the issue is reproduced in all versions of IE/Edge browsers)

Algorithm: 

1. First, a hidden canvas is created;
2. Canvas is rendered using a biqubic transformation algorithm;
3. The pixelated image link src is substituted by hight quality canvas img stream result;
4. data-src attribute to keep the img reference;
5. Finally, canvas is removed.

P.S.:
Parameters to consider:
- convertTo: 'img' or 'canvas'
- dataScr: true, //save scr attribute value to data-src
- canvas 2d vs WebGL (much faster),
- crossOrigin: 'anonymous' //otherwise security error (Chrome, IE checked)