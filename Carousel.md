# np-ui-carousel
## Angular 9 Native Carousel component.
### Import Module
````ts
import { NpUiCarouselModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-carousel [items]="items"></np-ui-carousel>
````
### Properties
* `items: any[]` **(Required to pass)**  
List of items to iterate in carousel.
* `itemTemplate: TemplateRef<any>` **(Required to pass)**  
Pass template to show carousel item.
* `autoPlay: boolean`  
Allow to automatic change slides.  
* `autoPlayInterval: number`  
Set time to change slides automatically (default time is 5000ms). 
* `visibleNum: number`  
Visible slides number at once. Default value is 1. 
* `scrollNum: number`  
Number of slide to scroll on click of next and prev button click. Default value is 1. 
* `currentPage: number`  
Which page number to be display on load time. Default value is 0.  
* `pauseOnHover: boolean`  
Pause on hover or not, only for autoplay slides. Default value is false.  
* `showNavigationArrows: boolean`  
Show navigation buttons or not. Default value is true.  
* `showNavigationIndicators: boolean`  
Show navigation indicators or not. Default value is true.  
* `styleClass: string`  
Add extra class on root element of component.  

### Apis
* `pause()`  
Pause autoplay.
* `start()`  
Start autoplay.
* `select(page: number)`  
Select page. Page number starts with 0.