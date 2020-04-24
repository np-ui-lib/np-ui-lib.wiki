# np-notification
## Angular 9 Native Notification component.
### Import Module
````ts
import { NpNotificationModule } from 'np-ui-lib';
````
### HTML
````html
<np-notification></np-notification>
````
Place this HTML in your root app component. Only one component per application.
### Model
Class `NpNotification` from 'np-ui-lib'.
Which has below properties:
* `type : string` **(Required to pass)**  
(Possible values are Success | Error | Warning | Info)  
* `header? : string`  
Header string or HTML.  
* `message : string` **(Required to pass)**  
String or HTML.
* `autoCloseTimeout? : number` (default is 10000ms)(auto close time in milliseconds)
### Service
Inject service `NpNotificationService` from 'np-ui-lib', to access methods in any component in app.
````ts
constructor(private notificationService: NpNotificationService) { }
````
### Method of service
* `show(msg : NpNotification)`
````ts
var msg = new NpNotification({ message: "This is success", type: "Success", autoCloseTimeout: 5000 });
this.notificationService.show(msg);
````
* `closeAll()`  
Removes all notifications.  

### Properties
* `styleClass: string`  
Add extra class on root element of component.
### To change location of notification:
Override `.np-nt-component` class to change location of notifications.
