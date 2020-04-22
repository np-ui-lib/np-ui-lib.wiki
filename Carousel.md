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
Which page number to be display on load time.  
* `pauseOnHover: boolean`  
Pause on hover or not, only for autoplay slides.  
* `showNavigationArrows: boolean`  
Show navigation buttons or not.  
* `showNavigationIndicators: boolean`  
Show navigation indicators or not.  
* `styleClass: string`  
Add extra class on root element of component.  