# np-accordion
## Angular 9 Native Accordion component.
### Import Module
````ts
import { NpAccordionModule, NpPanelModule} from 'np-ui-lib';
````
### HTML
````html
<np-accordion>
   <np-panel [title]="title" id="panelSpecification">
   <!-- Content goes here -->
   </np-panel>
   <!-- Add other panels like above -->
</np-accordion>
````
### Properties of np-panel component which are working in accordion are
* `title : string | TemplateRef<any>` **(Required to pass)**  
Title of panel, plain Text or HTML in string format.  
Else pass reference of angular template.
* `id: string` **(Required to pass)**  
Set id to identify element.
* `height : number`  
Set max height to panel in px.  

### Properties of np-accordion component  
* `defaultOpenIndex: number`  
If default open index property is set then this panel will be set as open on load time.
* `allowMultipleOpen: boolean`  
Set this to true, to open only one panel at a time, previous will be closed automatically.  
Default value is false.  
* `styleClass : string`  
Add extra class on root element of component.   

### Methods of np-accordion component
* `expandById(id: string)`   
Expand panel by id.  
* `expandByIndex(idx: number)`   
Expand panel by tab index, index start with 0.  