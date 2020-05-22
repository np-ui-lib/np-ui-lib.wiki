# np-tags
## Angular 9 Native Tags component.
### Import Module
````ts
import { NpTagsModule } from 'np-ui-lib';
````
### HTML
````html
    <np-tags 
        [(ngModel)]="tags1" 
        [searchResult]="searchResult1" 
        [isServerSide]="true" 
        (onSearch)="onSearch1($event)">
    </np-tags>
````
### Properties
* `ngModel : any[]` **(Required to pass)**
* `disabled : boolean`    
* `required : boolean`
* `placeholder : string`
* `isServerSide: boolean`  
Is data needs to search from server side or not. If set to true then `onSearch` api will be called on searching tags.
If this property is set to false then `searchResult` needs to pass on load time.
* `searchResult : BehaviorSubject<any[]>` **(Required to pass)**  
List of search result, Use **.next()** method of **BehaviorSubject** to pass data.
* `allowCreateNew : boolean`  
Allow new record if not exists in search result.
* `displayKey : string`  
Name of the property which need to display. Need to pass when search result is type of any[].
* `itemTemplate : TemplateRef<any>`  
Template to show in search results. Where **item** is each record from search result, and **keyword** is search keyword.
````HTML
    <ng-template #optionTemplateRef let-item="item" let-keyword="keyword">
        <span [innerHTML]="item.name | npHighLight : keyword"></span><span> ({{item.age}})</span>
    </ng-template>
````
* `maxResultLimit : number`  
Maximum records to be display in search result.
* `minSearchCharLimit : number`  
Minimum characters required to search.
* `styleClass : string`  
Add extra class on root element of component.
* `isTreeView: boolean`  
Set treeview inside tags, pass `searchResult ` with type of **BehaviorSubject<NpTreeViewItem[]>**.
Default value is false.

### Methods
* `onChange(value : any)`  
Change event.
* `onSearch(keyword : String)` **(Required to pass)**  
This method will be called when any search keyword changes.

### Highlight search keyword
* For string or any type search result in tags search keyword text will be shown as highlighted by default.  
* For template based tags need to set highlight pipe as shown in example above.  
To use highlight in templates, import below in root module,
````ts
import { NpHightLightPipe, NpUtility } from 'np-ui-lib';
````
And add pipe in providers.
````ts
providers: [NpHightLightPipe]
````