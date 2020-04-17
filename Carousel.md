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
* `items: any[]`  
List of items to iterate in carousel.
* `itemTemplate: TemplateRef<any>`  
Pass template to show carousel item.
* `autoPlay: boolean`  
Allow to automatic change slides.  
* `autoPlayInterval: number`  
Set time to change slides automatically (default time is 5000ms). 
* `visibleNum: number`  
Visible slides number at once.  
* `currentPage: number`  
Current page number to load time.  
* `styleClass: string`  
Add extra class on root element of component.  