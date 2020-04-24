# np-modal
## Angular 9 Native Modal component.
### Import Module
````ts
import { NpUiModalModule } from 'np-ui-lib';
````
### HTML
````html
<np-modal>
    <np-modal-header>
        <!-- Header content -->
    </np-modal-header>
    <np-modal-content>
       <!-- Body content -->
    </np-modal-content>
    <np-modal-footer>
       <!-- Footer content -->
    </np-modal-footer>
</np-modal>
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