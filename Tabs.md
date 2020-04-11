# np-ui-tabs
## Angular 9 Native tabs component.
### Import Module
````ts
import { NpUiTabsModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-tabs>
    <np-ui-tab [id]="'tabDetails'" [title]="'Details'">
        <!-- tab Content goes here -->
    </np-ui-tab>
      <!-- Add other tabs like above -->
</np-ui-tabs>
````
### Properties of np-ui-tab component
* `title : string | TemplateRef<any>` **(Required to pass)**  
Title of panel, plain Text or HTML in string format.  
Else pass reference of angular template.
* `id : string`  **(Required to pass)**  
Pass string id to identify element.
* `active: boolean`  
Set tab default active, only one active tab at a time.  
On load time active tab content will be displayed.  
If no active tab is set then first tab will be set as active which is not disabled.
* `disabled: boolean`  
Set tab disabled.
* `height : number`  
Set max height to tab in px.  

### Properties of np-ui-tabs component
* `styleClass : string`  
Add extra class on root element of component.   
Use pre-defined classes like np-pn-success, np-pn-danger, np-pn-warning, np-pn-info.  

### Methods of np-ui-tabs component
* `selectTabById(id: string)`   
Select tab by id.  
* `selectTabByIndex(idx: number)`   
Select tab by tab index, index start with 0.  
* `showLoader()`   
Show loader.
* `hideLoader()`   
Hide loader.

### Apis of np-ui-tabs component
* `onTabChange(tab : NpUiTabComponent)`  
This method will be called on every tab change and active tab will be passed in argument.
Lazy loading of data can be achieved using this method.
