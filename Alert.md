# np-alert
## Angular 9 Native Alert component.
### Import Module
````ts
import { NpAlertModule } from 'np-ui-lib';
````
### HTML
````html
<np-alert type="Success" showCloseButton="true">
   <!-- Content goes here -->
</np-alert>
````
### Properties
* `type: string`  
Type of alert, possible values are Success | Error | Warning | Info.
* `showCloseButton: boolean`  
Show close button.  
* `autoClose: boolean`   
Allow to auto close.  
* `autoCloseTimeout: boolean`   
Auto close timeout in ms. Default is 10000 ms.  
* `styleClass : string`  
Add extra class on root element of component.   