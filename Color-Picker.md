# np-ui-color-picker
## Angular 9 Native color picker component.
### Import Module
````ts
import { NpUiColorPickerModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-color-picker 
    [(ngModel)]="currentColor">
</np-ui-color-picker>
````
### Properties
* `ngModel : string` **(Required to pass)** 
* `disabled : boolean`
* `required : boolean`
* `placeholder : string`
* `defaultOpen : boolean`  
Set component open, not possible to close.
* `colors : string[]`  
Pre defined colors list.
* `hideColorInput : boolean`  
Hide color picker input box, only selected color and close button will be display.
* `styleClass : string`  
Add extra class on root element of component.
### Apis
* `getSelectedRGB()`  
Get selected color in RGB format.
### Methods
* `onChange(value : string)`  
Change event.

**Note :** Need to import below CSS from node modules to main style file.
````css
@import "~@angular/cdk/overlay-prebuilt.css";
````