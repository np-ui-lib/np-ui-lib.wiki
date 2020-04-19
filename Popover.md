# np-ui-popover
## Angular 9 Native Popover component.
### Import Module
````ts
import { NpUiPopoverModule } from 'np-ui-lib';
````
### HTML
````html
    <a np-ui-popover 
        [header]="'This is link A'" 
        [body]="'Description of Link A.'">
        Link A
    </a>
````
### Properties
* `header: string | TemplateRef<any>`  
Pass string or template reference for header.
* `body: string | TemplateRef<any>`  
Pass string or template reference for body.
* `showOnClick: boolean`  
Popover will default open on mouseover event, but to open it on click event set this property to true.
* `placement : string`  
Possible values are left | right | top | bottom, default value is 'bottom'
* `styleClass: string`  
Add extra class on root element of component.  

### Apis
To access Apis declare variable like below
````HTML
    <a np-ui-popover #myPopoverD="NpUiPopoverDirective" [header]="'This is link D'" [body]="myPopoverDBody" 
     [showOnClick]="true">Link D</a>
````
````ts
  @ViewChild("myPopoverD") myPopoverD: NpUiPopoverDirective;
  myPopoverD.show();
  myPopoverD.close();
````
* `show()`  
Show popover.
* `close()`  
Close popover.  