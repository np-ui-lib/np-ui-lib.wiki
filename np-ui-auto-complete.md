# np-ui-auto-complete
Angular 9 Native auto complete component.

## HTML
````html
    <np-ui-auto-complete [(ngModel)]="auto1" [searchResult]="searchResult1" (onSearch)="onSearch1($event)">
    </np-ui-auto-complete>
````

## Properties
1.  `ngModel` : string  
    Value variable for two way data binding.  
2.  `disabled` : boolean  
    Set component is disabled or not.  
3.  `required` : boolean  
    Default value is false.   
4.  `searchResult` : BehaviorSubject<any[]>  
    Pass search result to this property using next method.  
5.  `allowCreateNew` : bool   
    Allow to create new record if not exists in search result. 
6.  `displayKey` : string  
    Key name of object which needs to display in input box.   
7.  `optionTemplate` : TemplateRef<any>  
    Pass template to show search result template based.   
8.  `maxResultLimit` : number  
    Max number to be allowed to show in search result.   
6.  `placeholder` : string  
    Set placeholder.  
8. `styleClass` : string  
    Set name of css class.  


## Methods
1.  `onChange()`  
    On change event binding for component.  
  
2.  `onSearch(keyword:String)`  
    On search this method will be fired, search keyword will be passed as parameter.  
