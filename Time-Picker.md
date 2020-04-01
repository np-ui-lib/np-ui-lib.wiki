# np-ui-time-picker
## Angular 9 Native time picker component.
### Import Module
````ts
import { NpUiTimePickerModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-time-picker 
    [(ngModel)]="startTime">
</np-ui-time-picker>
````
### Properties
* `ngModel : string`**(Required to pass)**
* `disabled : boolean`
* `required : boolean`
* `placeholder : string`
* `defaultOpen : boolean`  
Set component open, not possible to close.
* `is24Hours : boolean`  
To set 24 hrs time format, default value false for this flag.
* `showNowButton : boolean`  
Show/hide now button, on click current time will be selected.  
* `hideSeconds : boolean`  
hide seconds dropdown from popup.
* `styleClass : string`  
Add extra class on root element of component.
### Apis
* `get24hrsTimeFormat()`  
return 24 hrs formatted time value.  
* `get12hrsTimeFormat()`  
return 12 hrs formatted time value.  
### Methods
* `onChange(value: string)`  
Change event

**Note :** Need to import below CSS from node modules to main style file.
````css
@import "~@angular/cdk/overlay-prebuilt.css";
````