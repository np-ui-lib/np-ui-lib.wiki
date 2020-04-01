# np-ui-date-picker
## Angular 9 Native date picker component.
````ts
import { NpUiDatePickerModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-date-picker 
    [(ngModel)]="startDate">
</np-ui-date-picker>
````
### Properties
* `ngModel : Date` **(Required to pass)**
* `format : string`  
Date format to display. Default format is "dd/MM/yyyy"
* `disabled : boolean`
* `required : boolean`
* `placeholder : string`
* `defaultOpen` : boolean  
Set component open, not possible to close.
* `minDate : Date`  
To disable dates before minimum date.
* `maxDate : Date`  
To disable dates after maximum date.
* `showTodayButton : boolean`  
To show today button, on click today's date will be selected.
* `disableWeekDays : string[]`  
To disable week days in component. Possible values for array are Su|Mo|Tu|We|Th|Fr|Sa.  
* `disableDates : Date[]`  
To disable dates in component.
* `dateLabels: any[]`
Show labels on dates.
````ts
[{ date : new Date(), label: "Today"}]
````
* `isStartMonthWithMonday : boolean`  
Start month with monday.
* `styleClass` : string  
Add extra class on root element of component. 
### Methods  
* `onChange(value : Date)`  
Change event

**Note :** Need to import below CSS from node modules to main style file.
````css
@import "~@angular/cdk/overlay-prebuilt.css";
````