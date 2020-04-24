# np-data-grid
## Angular 9 Native Data Grid component.
### Features
* Maximum row handling capacity is upto 10,00,000 in client side mode
* Client/Server side Paging
* Client/Server side Filtering
* Client/Server side Sorting
* Single and Multiple row selection
* Master-Detail row section
* Get/Set Column configurations
* Store state of grid and change from dropdown  
(show/hide column, filters values and sorting is also saved in state).
* Column drag and drop.
* Summary in datagrid footer.
* Resize columns width
* OData support for server side

### Import Module
````ts
import { NpUiDataGridModule } from 'np-ui-lib';
````

### HTML
````html
<np-data-grid 
    [columns]="gridColumns" 
    [dataSource]="gridDataSource" 
    [multiColumnSortEnable]="true"
    [masterDetailTemplate]="masterDetailTemplate" 
    [height]="400" 
    [width]="1000" 
    [multiRowSelectEnable]="true">
</np-data-grid>
````

### Properties
1.  `[columns]`  
    Example:
    ````javascript
    [
        { dataField: "Id", visible: true, width: 100, caption: "Id", dataType: DataTypes.Number, sortEnable: true, filterEnable: true, onCellClick: this.cellClicked },
        { dataField: "FirstName", visible: true, width: 150, caption: "First Name", dataType: DataTypes.String, sortEnable: true, filterEnable: true }
    ]
    ````    
    1.1 `dataType` property is for setting type of data. use **DataTypes** to get possible values.  
    ( data types are string, number, boolean, date)  
    1.2 `dataField` is name of the property from datasource array. Needs to be same as it retrived in data source.  
    1.3 `caption` is for setting column header, if not set then "dataField" will be displayed as caption.  
    1.4 Set `sortEnable` and `filterEnable` on column basis (default false)  
    1.5 `cellTemplate` : TemplateRef<any>, pass template to grid column, row data will be bind as let-row="row".  
    1.6 `onCellClick` bind on cell click event, in argument column data is passed for which column is clicked.  
    1.7 `rightAlignText` : boolean , to make text right aligned.  
    1.8 Filter event will fired on change event of filter input/filter type.  
  
1.  `[dataSource]`  : BehaviorSubject<DataSource>
    Where **DataSource** has below properties:  
    `data` : any[] => Array of data  
    `total` : number => Count of total records. (Only need to pass for server oprations)  
    `summary` : any => summary data object of any type  
    After data load, pass object of DataSource to this observable using .next() method.
    
1.  `[isServerOperations]` : boolean => Set server opration true or false. Default value is false.    
    
1.  `[multiColumnSortEnable]`  
    if set to true then multiple columns can be sorted. Need to set sortEnable = true in column too.  
    Default table is working on single column sort.  
  
1.  `[height]`: number  
    add number to set height of data grid in px (default height is auto)  
  
1.  `[width]`: number  
    add number to set width of data grid in px (default width is auto)  
  
1.  `[key]`: string  
    give primary column dataField as key. (default first column will be taken as key).  
 
1.  `[multiRowSelectEnable]` : boolean OR `[singleRowSelectEnable]` : boolean  
    Will show checkboxes in first column to select single/multiple rows.  
      
1.  `[masterDetailTemplate]` : TemplateRef<any>  
    Pass TemplateRef<any> type object to above attribute to dispay master child grid.  
    if masterDetailTemplate is passed then +, - icons will be displayed to open/close child view.   
      
1. `[showColumnChooser]` : boolean  
    want to show button for column chooser or not.  
    if set to true then on top of the data grid one button is avalable,  
    where list of columns will be shown with Check boxes.  
    On selecting check boxes columns will be show/hide.  
    Column drag and drop is also given inside column chooser.  
      
1. `[title]` : string  
    give title to datagrid  
    type is string.  
      
1. `[enableStateStoring]` : boolean  
    enable state storing or not, default is false.  
    if state storing is enabled then only controls are visible for state storing.  
      
1. `[noDataMessage]` : string  
    Message will be displayed if no data found for data grid.  
    Default value is "No Data Found."  
      
1. `[showFilters]` : boolean  
    default value of show filters is true, this is only used to show/hide row of filters.  
    If any visible column is defined with filterEnable true then filters will be shown for that column,  
    but using this showFilter property you can show/hide whole row of filters.  
      
1. `[showSummary]`  
    default value is false. To show/hide summary at footer of datagrid.  
  
1. `[summaryTemplate]` : TemplateRef<any>  
    Template reference for summary at footer of datagrid.  
    **CLIENT SIDE**  
    To show summary in client side pass summary variable in DataSource.summary.  
    Which data is accessible in template context.   
    **SERVER SIDE**  
    To show summary in client side pass summary variable in CustomStore.summary.  
    Which data is accessible in template context.  
      
1. `[allowColumnReorder]`: boolean
    Set allow columns reorder or not
      
1. `[allowColumnResize]`: boolean
    Set allow columns resize or not

1. `[isODataOperations]` : boolean
    Default value is false, if this option is set to true, then in **onLoadData** argument odataQuery is passed.  
    Which will be used in fetching data using OData.

1. `[allowExport]` : boolean  
    Default value is false, if this option is set to true, then in toolbar button is visible with CSV file icon,  
    On clicking this button it will download file with all data in .csv format.
    For Client side => all data is available in file.
    For Server side => it will call to onLoadData to retrive all data, and then download file with all data.  

1. `[isServerExport]` : boolean  
    Is export on server side or client side, In client side file will be downloaded with all data.  
    In server side, `onServerExport` API will be called, in which load parameters will be passed, Where file need to be 
    downloaded from server.

1. `[showToolBar]` : boolean  
    Default value is false, if this option is set to true, then toolbar will be visible. This property must be set true to utilize export to CSV, show/hide filters button, column chooser, and state management.
      
1. `[pageSize]` : number
    Set pagesize as default.
  
1. `[singleRowExpand]`: boolean  
    To expand/collapse only single row set this property to true.

1. `[expandRowOnClick]`: boolean  
    To expand/collapse on row click set this property to true.  

1. `[selectRowOnClick]`: boolean  
    To select/unselect row on click set this property to true.  

1. `[styleClass]`: string  
    Add extra class on root element of component.  

### Apis
1.  `goToPage(pageNumber: number)`  
    set page given in argument as current page  
      
1.  `getSelectedRowKeys()`  
    get selected rows  
      
1.  `reset()`  
    reset data grid (remove sorting, filtering, selection)  
      
1.  `sortByColumn(dataField: string, direction: SortDirections)`  
    sort by column and direction  
      
1.  `filterByColumn(dataField: string, keyword: string, type: FilterTypes)`  
    filter by column name and keyword. Keyword will be based on datatype of column.  
      
1.  `selectAll()`  
    select all rows  
      
1.  `deSelectAll()`  
    deselect all rows  
      
1.  `showLoader()`  
    show loader icon into grid UI  
      
1.  `hideLoader()`  
    hide loader icon from grid UI  
      
1. `showColumnByIndex(idx: number)`  
    show column by index value. Start with index 0.  
      
1. `hideColumnByIndex(idx: number)`  
    hide column by index value. Start with index 0.  
      
1. `hideColumnByDataField(dataField: string)`  
    show column by field value  
      
1. `showColumnByDataField(dataField: string)`  
    hide column by field value  
      
1. `getTotalRows()`  
    returns total rows count.  
      
1. `getCurrentPageNumber()`  
    returns current page number.  
      
1. `getPageSize()`  
    returns page size.  
      
1. `getTotalPages()`  
    returns number of total pages in grid  
      
1. `closeAllChild()`  
    close all open childs  
      
1. `getFilterColumns()`  
    get filter columns list  
      
1. `getSortColumns()`  
    get sort columns list  

1. `getColumns()`  
    get columns list with current configurations  
      
1. `setColumns(columns: Column[])`  
    set columns configurations to data grid.  
      
1. `getAllState()`  
    get all state data which stored in data grid  
     
1. `setAllState(states: State[])`  
    set list of state to data grid.  
    parameter is array of State object.  
      
1. `refresh()`  
    refresh current view data only.  
      
1. `removeAllFilters()`  
    remove all filters from grid all columns.  
     
1. `removeAllSortings()`  
    remove all sortings from grid all columns.  

### Methods  
1.  `onRowClick(event)`  
    bind on row click event.  
    event.data contains the data of clicked row.  
      
1.  `onSelect(event)`  
    bind on row select event  
    fires when user select any row/ select all rows.  
    event.data contains the selected row key/keys.  
      
1.  `onDeselect(event)`  
    bind on row de-select event  
    fires when user de select any row or deselect all rows.  
    event.data contains the de selected row key/keys  
      
1.  `onInit()`  
    event fired at view initialization start.  
      
1.  `onAfterInit()`  
    event fired after view initialize.  
      
1.  `onLoadData(optaions : loadOptions)` 
    This function has parameters like `pageNumber`, `pageSize`, `sortColumns`, `filterColumns`.  
    Where `sortColumns` is an array of {dataField : string, sortDirection: string}.  
        possible values for sortDirection are asc, desc.  
    Where `filterColumns` is an array of  
    ````javascript
    { dataField : string, filterOperator: string, filterValue: string, dataType: string}
    ````
    possible values for **filterOperator** are startswith, endswith, contains, gt, lt, ge, le, eq, ne.  
    possible values for **dataType** are number, string, date, boolean.  
  
1.  `onStatesUpdate()`
    On Add/Save/Delete of state this function will be called.

1.  `onServerExport(optaions : loadOptions)`
    If `isServerExport` is set to true, then on clicking export button this method will be called which contains loadoptions as parameter.