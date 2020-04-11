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
* `items: CarouselItem[]`  
List of images and captions.  
**CarouselItem** contains below properties:  
1. `imageUrl: String`
1. `caption: string`
* `automaticSlideChange: boolean`  
Allow to automatic change slides.  
* `slideChangeTime: number`  
Set time to change slides automatically (default time is 5000ms). 
* `styleClass: string`  
Add extra class on root element of component.