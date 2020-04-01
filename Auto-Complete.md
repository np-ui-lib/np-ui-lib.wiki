# np-ui-auto-complete
## Angular 9 Native Auto Complete component.
### Import Module
````ts
import { NpUiAutoCompleteModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-auto-complete
    [(ngModel)]="user"
    [searchResult]="userList"
    (onSearch)="onSearchUser($event)">
</np-ui-auto-complete>
````
### Properties
* `ngModel : any` **(Required to pass)**
* `disabled : boolean`    
* `required : boolean`
* `placeholder : string`
* `searchResult : BehaviorSubject<any[]>` **(Required to pass)**  
List of search result, Use **.next()** method of **BehaviorSubject** to pass data.
* `allowCreateNew : boolean`  
Allow new record if not exists in search result.
* `displayKey : string`  
Name of the property which need to display. Need to pass when search result is type of any[].
* `optionTemplate : TemplateRef<any>`  
Template to show in search results. Where **item** is each record from search result, and **keyword** is search keyword.
````HTML
    <ng-template #optionTemplateRef let-item="item" let-keyword="keyword">
        <span [innerHTML]="item.name | npUiHighLight : keyword"></span><span> ({{item.age}})</span>
    </ng-template>
````
* `maxResultLimit : number`  
Maximum records to be display in search result.
* `minSearchCharLimit : number`  
Minimum characters required to search.
* `styleClass : string`  
Add extra class on root element of component.
### Methods
* `onChange(value : any)`  
Change event.
* `onSearch(keyword : String)` **(Required to pass)**  
This method will be called when any search keyword changes.

### Highlight search keyword
* For string or any type search result in auto complete search keyword text will be shown as highlighted by default.  
* For template based auto complete need to set highlight pipe as shown in example above.  
To use highlight in templates, import below in root module,
````ts
import { NpUiHightLightPipe, NpUiUtility } from 'np-ui-lib';
````
And add pipe in providers.
````ts
providers: [NpUiHightLightPipe]
````

**Note :** Need to import below CSS from node modules to main style file.
````css
@import "~@angular/cdk/overlay-prebuilt.css";
````