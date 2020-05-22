# np-card
## Angular 9 Native Card component.
### Import Module
````ts
import { NpCardModule } from 'np-ui-lib';
````
### HTML
````html
<np-card>
    <np-card-header>Header</np-card-header>
    Body content here
    <np-card-footer>Footer</np-card-footer>
</np-card>
````
`np-card-header` and `np-card-footer` are optional.  
Here `np-card-header` has no margins, and `np-card-footer` has background color set.  
In body section any HTML can be set.