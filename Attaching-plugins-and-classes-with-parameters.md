```html
<div data-attach="Carousel" data-carousel-options='{ "width": 100 }'>
..
</div>
```
```js
Attach.add('Carousel', function(el){
  new Carousel($(el), $(el).data('carousel-options'));
});
```
```js
$(document).ready(function(){
  Attach.run();
});
```