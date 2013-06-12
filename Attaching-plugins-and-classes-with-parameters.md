###jQuery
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
###MooTools
```html
<div data-attach="Carousel" data-carousel-options="{'width': 100}">
..
</div>
```
```js
Attach.add('Carousel', function(el){
  new Carousel($(el), JSON.decode($(el).get('data-carousel-options')));
});
```
```js
window.addEvent('domready', function () {
  Attach.run();
});
```