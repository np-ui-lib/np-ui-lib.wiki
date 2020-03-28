# np-ui-switch
## Angular 9 Native Switch component.
### Import Module
````ts
import { NpUiSwitchModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-switch 
    [(ngModel)]="isAllow">
</np-ui-switch>
````
### Properties
* `ngModel` : boolean **(Required to pass)**
* `disabled` : boolean  
* `required` : boolean
* `trueLabelText` : string  
True button text in string format, normal text or HTML   
* `falseLabelText` : string  
False button text in string format, normal text or HTML  
* `styleClass` : string  
Add extra class on root element of component.
### Methods
* `onChange(value : boolean)`  
Change event.