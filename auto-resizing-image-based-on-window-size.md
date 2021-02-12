
### style
```
  <style>
    .portrait {
      width: auto;
      height: 100%;
    }

    .landscape {
      width: 100%;
      height: auto;
    }
  </style>
```

### HTML

- landscape
```
<img id='picture' src="./img03.jpg" class="landscape">
```

- landscape
```
<img id='picture' src="./img03.jpg" class="portrait">
```

### JavaScript

This JavaScript will modify the class of an image based on its width/length ratio. 

```
  <script>
    (function() {
      const image_class = function() {

        const image = document.getElementById('picture');

        if (image.width < image.height) {
          console.log('tatetnaga');
          image.className = 'portrait';
        } else {
          console.log('yokonaga');
          image.className = 'landscape';
        }
      }

      window.addEventListener('load', image_class, false);

    })();
  </script>
```
