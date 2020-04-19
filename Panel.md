# np-ui-panel
## Angular 9 Native Panel component.
### Import Module
````ts
import { NpUiPanelModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-panel [title]="title" [id]="'pnlDetails'">
   <!-- Content goes here -->
</np-ui-panel>
````
### Properties
* `title : string | TemplateRef<any>` **(Required to pass)**  
Title of panel, plain Text or HTML in string format.  
Else pass reference of angular template.
* `id: string` **(Required to pass)**  
Set id to identify element.
* `disabled: boolean`  
Set panel disabled. Default value is false.
* `isOpen: boolean`  
Set panel expand or collapse. Default value is true. as by default panel will be displayed open.
* `allowToMinimize : boolean`  
Show button to open/close.  
* `allowToZoom : boolean`  
Show button to zoom in / zoom out.  
* `allowToClose : boolean`  
Show button to close.  
* `height : number`  
Set max height to panel in px.  
* `styleClass : string`  
Add extra class on root element of component.   
Use pre-defined classes like np-pn-success, np-pn-danger, np-pn-warning, np-pn-info.  