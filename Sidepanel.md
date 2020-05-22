# np-sidepanel
## Angular 9 Native Sidepanel component.
### Import Module
````ts
import { NpSidepanelModule } from 'np-ui-lib';
````
### HTML
````html
<np-sidepanel #sidePanelTop [top]="'0'">
    <h1>Top sidepanel example</h1>
</np-sidepanel>
````
### Properties
* `top : number`    
* `bottom : number`    
* `left : number`    
Default is on left side.  
* `right : number`    
* `height : number | string`    
If pass as number then then consider in px.  
* `width : number | string`    
If pass as number then then consider in px.  

### Apis
* `open()`  
Open Sidepanel.  
````
this.sidePanelTop.open();
````
* `close()`
Close sidepanel.  
````
this.sidePanelTop.close();
````