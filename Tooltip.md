# np-ui-tooltip
## Angular 9 Native Tooltip component.
### Import Module
````ts
import { NpUiTooltipModule } from 'np-ui-lib';
````
### HTML
````html
<span np-ui-tooltip [text]="'This is left tooltip.'" [placement]="'left'">
    Hover me for left tooltip
</span>
````
### Properties
* `text: string | TemplateRef<any>`  
string text to show on tooltip
````html
    <span np-ui-tooltip [text]="tooltipBottom" [placement]="'bottom'">
        Hover me for bottom
        tooltip
        <ng-template #tooltipBottom>
            <i>This is bottom tooltip.</i>
        </ng-template>
    </span>
````
* `placement : string` Possible values are left | right | top | bottom, default value is 'bottom'
* `styleClass: string`  
Add extra class on root element of component.  