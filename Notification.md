# np-ui-notification
## Angular 9 Native Notification component.
### Import Module
````ts
import { NpUiNotificationModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-notification></np-ui-notification>
````
Place this HTML in your root app component. Only one component per application.
### Model
Class `NpUiNotification` from 'np-ui-lib'.
Which has below properties:
* `message : string` **(Required to pass)**
* `type : string` **(Required to pass)**(Possible values are Success|Warning|Error|Info)
* `header? : string`
* `timeout? : number` (default is 10000ms)(auto removal time in milliseconds)
### Service
Inject service `NpUiNotificationService` from 'np-ui-lib', to access methods in any component in app.
````ts
constructor(private notificationService: NpUiNotificationService) { }
````
### Method of service
* `show(msg : NpUiNotification)`
````ts
var msg = new NpUiNotification({ message: "This is success", type: "Success" });
this.notificationService.show(msg);
````
### Properties
* `styleClass: string`  
Add extra class on root element of component.
### To change location of notification:
Override `.np-nt-component` class to change location of notifications.
