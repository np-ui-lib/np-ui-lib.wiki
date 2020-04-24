# np-dropdown
## Angular 9 Native Dropdown component.
### Import Module
````ts
import { NpDropdownModule } from 'np-ui-lib';
````
### HTML
````html
<np-dropdown 
    [(ngModel)]="dropdownVal1" 
    [items]="data">
</np-dropdown>
````
### Properties
* `ngModel : any` **(Required to pass)**
* `disabled : boolean`    
* `required : boolean`
* `placeholder : string`
* `items : any[]` **(Required to pass)**  
List of items to show in dropdown.
* `displayKey : string`  
Name of the property which need to display. Need to pass when search result is type of any[].
* `itemTemplate : TemplateRef<any>`  
Template to show in search results. Where **item** is each record from search result, and **keyword** is search keyword.
````HTML
    <ng-template #itemTemplate let-item="item">
        <span [innerHTML]="item.name></span><span> ({{item.id}})</span>
    </ng-template>
````
* `styleClass : string`  
Add extra class on root element of component.
### Methods
* `onChange(value : any)`  
Change event.