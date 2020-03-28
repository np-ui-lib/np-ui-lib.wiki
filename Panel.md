# np-ui-panel
## Angular 9 Native Panel component.
### Import Module
````ts
import { NpUiPanelModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-panel [title]="title">
   <!-- Content goes here -->
</np-ui-panel>
````
### Properties
* `title : string` **(Required to pass)**  
Title of panel, plain Text or HTML in string format.  
* `allowMinimize : boolean`  
Show button to open/close.  
* `allowZoom : boolean`  
Show button to zoom in / zoom out.  
* `allowRemove : boolean`  
Show button to remove.  
* `bodyHeight : number`  
Set height to body of panel.  
* `styleClass : string`  
Add extra class on root element of component. 