# np-ui-accordion
## Angular 9 Native Accordion component.
### Import Module
````ts
import { NpUiAccordionModule, NpUiPanelModule} from 'np-ui-lib';
````
### HTML
````html
<np-ui-accordion>
   <np-ui-panel [title]="title" id="panelSpecification">
   <!-- Content goes here -->
   </np-ui-panel>
   <!-- Add other panels like above -->
</np-ui-accordion>
````
### Properties of np-ui-panel component which are working in accordion are
* `title : string | TemplateRef<any>` **(Required to pass)**  
Title of panel, plain Text or HTML in string format.  
Else pass reference of angular template.
* `id: string` **(Required to pass)**  
Set id to identify element.
* `height : number`  
Set max height to panel in px.  

### Properties of np-ui-accordion component  
* `defaultOpenIndex: number`  
If default open index property is set then this panel will be set as open on load time.
* `singleOpenAtOnce: boolean`  
Set this to true, to open only one panel at a time, previous will be closed automatically.  
Default value is false.  
* `styleClass : string`  
Add extra class on root element of component.   

### Methods of np-ui-accordion component
* `expandById(id: string)`   
Expand panel by id.  
* `expandByIndex(idx: number)`   
Expand panel by tab index, index start with 0.  