###jQuery
```html
<div data-attach="Carousel" data-carousel-options='{ "width": 100 }'>
..
</div>
```
```js
Attach.add('Carousel', function(el){
  if (!$(el).data('Carousel'))
    $(el).data('Carousel', new Carousel($(el), $(el).data('carousel-options')));
});
```
You may want to access instance later, this is easy because it is stored against the element.
```js
var carousel = $(el).data('Carousel');
carousel.showNext();
```
###MooTools