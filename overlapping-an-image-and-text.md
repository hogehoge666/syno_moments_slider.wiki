
### HTML

put texts and buttons into the same div as the image.

```
        <div class="modal-body">
          <p id='info'>2021/2/13</p>
          <button id="stop" type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
          <img id='picture' src="./img03.jpg">
        </div>
```

### CSS

define style

```
    .modal-body p {
      position: absolute;
      top: 1%;
      left: 1%;
      font-size: 30px;
    }

    .modal-body button {
      position: absolute;
      top: 1%;
      right: 1%;
      font-size: 30px;
    }
```