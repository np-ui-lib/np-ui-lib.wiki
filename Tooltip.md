# np-ui-tooltip
## Angular 9 Native Tooltip component.
### Import Module
````ts
import { NpUiTooltipModule } from 'np-ui-lib';
````
### HTML
````html
<span np-ui-tooltip [tooltipText]="'This is left tooltip.'" [placement]="'left'">
    Hover me for left tooltip
</span>
````
### Properties
* `tooltipText : string`  
string text to show on tooltip
* `tooltipTemplate : TemplateRef<any>`
Pass template reference to show in tooltip
````html
    <span np-ui-tooltip [tooltipTemplate]="tooltipBottom" [placement]="'bottom'">
        Hover me for bottom
        tooltip
        <ng-template #tooltipBottom>
            <i>This is bottom tooltip.</i>
        </ng-template>
    </span>
````
Pass either **tooltipText** or **tooltipTemplate**.
* `placement : string` Possible values are left | right | top | bottom, default value is 'bottom'
* `styleClass: string`  
Add extra class on root element of component.  