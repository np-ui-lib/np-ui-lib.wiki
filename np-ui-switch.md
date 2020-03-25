# np-ui-switch
Angular 9 Native switch component.

## HTML
````html
<np-ui-switch [(ngModel)]="isAllow">
</np-ui-switch>
````

## Properties
1.  `ngModel` : boolean  
    Selected value  
2.  `disabled` : boolean    
    Set component is disabled or not.   
3.  `required` : boolean  
    Default value is false.  
4.  `trueLabelText` : string  
    True button text in string format, normal text or HTML   
5.  `falseLabelText` : string  
    False button text in string format, normal text or HTML  
6. `styleClass` : string  
    set name of css class.  

## Methods
1.  `onChange()`  
    On change event binding for component.  