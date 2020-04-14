# np-ui-modal
## Angular 9 Native Modal component.
### Import Module
````ts
import { NpUiModalModule } from 'np-ui-lib';
````
### HTML
````html
<np-ui-modal>
    <np-ui-modal-header>
        <!-- Header content -->
    </np-ui-modal-header>
    <np-ui-modal-content>
       <!-- Body content -->
    </np-ui-modal-content>
    <np-ui-modal-footer>
       <!-- Footer content -->
    </np-ui-modal-footer>
</np-ui-modal>
````
### Properties
* `height: number`  
Height of modal  
* `width: number`  
Width of modal.
* `styleClass: string`  
Add extra class on root element of component.  

### Apis
* `open()`  
Open modal overlay.  
* `close()`  
Close modal overlay. 
* `showLoader()`  
Show loader in modal.  
* `hideLoader()`  
Hide loader in modal.