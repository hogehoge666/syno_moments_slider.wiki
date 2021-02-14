

### JavaScript
- add event listeners inside a DOMContentLoaded event
- DOMContentLoaded is triggered after the document is done loaded, but images are yet to do so

```
      document.addEventListener('DOMContentLoaded', () => {
        document.getElementById('start').addEventListener('click', () => {
          startSlideshow();
        }, false);

      }, false);
```