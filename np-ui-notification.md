# np-ui-notification
Angular 9 Native notification component.

## HTML
````html
<np-ui-notification></np-ui-notification>
````
Place this HTML in your root app component, and inject module `NpUiNotificationModule` from package in root app module.

## Model
Use Class `NpUiNotification` from package.
Which has below properties:
- `message`: string
- `type`: string (Success|Warning|Error|Info)
- `header`: string
- `timeout`: number (default is 10000)(auto removal time in milliseconds)

## Service
Inject service `NpUiNotificationService` from package, to access methods in any component in app.

## Method
````
this.notificationService.show(msg);
````
Use `show` method of `NpUiNotificationService`. Which accepts object of class `NpUiNotification` as input parameter.

## CSS
Override `.np-nt-component` class to change location of notifications.
