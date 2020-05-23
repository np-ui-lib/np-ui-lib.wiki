# np-loader
## Angular 9 Native Loader component.
### Import Module
````ts
import { NpLoaderModule } from 'np-ui-lib';
````
### HTML
````html
<div [np-loader]="true"></div>
````
### Properties 
* `height: number`  
Set height of loader, it's optional. Height will be set in px.  

Set this variable to true/false to show/hide loader in div.  
For Application level loader, you can create service to make this variable change and add `[np-loader]` attribute on body or main container div.

**To show loader in other components like datagrid, tabs, add div as parent tag with `[np-loader]` attribute.**