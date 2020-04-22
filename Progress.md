# np-ui-progress
## Angular 9 Native Progress component.
### Import Module
````ts
import { NpUiProgressModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-progress [value]="10"></np-ui-progress>
````
### Properties
* `value: number`  
Percentage to show progress completed.
* `striped: boolean`  
Set to true for showing striped ui for progress bar.  
* `animated: boolean`  
Set to true for showing animated ui for progress bar.  
* `indeterminate: boolean`  
If indeterminate is set to true then loader will continuously running, no percentage value is required to set.  
* `showLable: boolean`  
Show percentage label for current progress or not.  
* `styleClass: string`  
Add extra class on root element of component.  
'np-pg-success', 'np-pg-danger', 'np-pg-warning', 'np-pg-info' are pre-defined classes.  
