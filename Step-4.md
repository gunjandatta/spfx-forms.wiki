### [[Previous Step|Step 3]]

# Customizing the List Forms

## SPFx List Form WebPart

The SharePoint REST Framework w/ Bootstrap has new webpart designed for SPFx. For this example, we will use the SPFxListFormWebPart to render the custom list form. This component will also be used for the webpart we will create to help apply/remove the custom list form.

### onRender Method

The render method for the SPFx extension will simply need to pass the SPFx extension information and the environment type. It will render the `ListForm` component also available in the library.

```ts
  public render(): void {
    // Render the custom form webpart
    WebParts.SPFxListFormWebPart({
      envType: Environment.type,
      spfx: this as any
    });
  }
```

### SPFxListFormWebPart Properties

The relevant properties for customizing a list form are shown below.

| Name | Type | Description |
| --- | --- | --- |
| envType | _number_ | The environment type. |
| onGetListInfo | _(props: Helper.IListFormProps) => Helper.IListFormProps_ | Customize the list query that loads the item/list information. |
| onDisplayFormRendering | _(props: IListFormDisplayProps) => IListFormDisplayProps;_ | Allows you to customize the list form display properties before rendering the display form. |
| onDisplayFormRendered | _(form?: IListDisplayForm) => void;_ | Triggered after the display form is rendered. |
| onEditFooterRendering | _(props: ITooltipGroupProps) => ITooltipGroupProps;_ | Allows you to customize the footer buttons. |
| onEditFormRendering | _(props: IListFormEditProps) => IListFormEditProps;_ | Allows you to customize the list form edit properties before rendering the edit form. |
| onEditFormRendered | _(form?: IListEditForm) => void;_ | Triggered after the edit form is rendered. |
| onSaving | _(values: any) => any;_ | Allows you to customize/default the item properties before saving/updating the item. |
| onSaved | _(item: any) => void;_ | Triggered after the list item is created. |
| spfx | _any_ | The SPFx extension/webpart object. |

#### onGetListInfo

The get list information properties can be updated to control the fields to render, and allows for an OData query for expanding complex field types.

| Name | Type | Description |
| --- | --- | --- |
| contentType | _string_ | The content type name to use to render the form. |
| excludeFields | _string[]_ | The internal field names to exclude from the form. |
| fields | _string[]_ | The internal field names to render. By default, the content type will determine the fields to render. |
| itemId | _number_ | The item id to load. |
| listName | _string_ | The list name. |
| loadAttachments | _boolean_ | Flag to load and render the attachments. |
| query | _OData_ | The OData query used to load an item. This is useful for expanding lookup field types. |
| webUrl | _string_ | The web containing the list. |

#### onDisplayFormRendering

To further customize the list form, you can use the following properties.

| Name | Type | Description |
| --- | --- | --- |
| className | _string_ | The class name to apply to the element. |
| displayAttachments | _boolean_ | Flag to display the attachments. |
| groupClassName | _string_ | The class name to apply to the group element. |
| rowClassName | _string_ | The class name to apply to the row element. |
| onControlRendered | _(ctrl: IFormControl, field: Types.SP.Field) => void;_ | Triggered after the field control is rendered. |
| onControlRendering | _(ctrl: IFormControlProps, field: Types.SP.Field) => IFormControlProps | Promise<IFormControlProps>;_ | Allows you to customize the field control. |
| onFormRendered | _(form:IForm) => void_ | Triggered after the form is rendered. |

#### onEditFormRendering

To further customize the list form, you can use the following properties.

| Name | Type | Description |
| --- | --- | --- |
| className | _string_ | The class name to apply to the element. |
| displayAttachments | _boolean_ | Flag to display the attachments. |
| groupClassName | _string_ | The class name to apply to the group element. |
| rowClassName | _string_ | The class name to apply to the row element. |
| onControlRendered | _(ctrl: IFormControl, field: Types.SP.Field) => void;_ | Triggered after the field control is rendered. |
| onControlRendering | _(ctrl: IFormControlProps, field: Types.SP.Field) => IFormControlProps | Promise&lt;IFormControlProps&gt;;_ | Allows you to customize the field control. |
| onFormRendered | _(form:IForm) => void_ | Triggered after the form is rendered. |

#### onEditFooterRendering

The edit form footer event will require you to return the tooltips group properties that is passed into the event. This will allow you to modify, add and/or remove tooltip buttons from the bottom of the form.

### [[Next Step|Step 5]]