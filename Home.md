# Introduction

**OmniForm** is a utility for generating Bootstrap Vue forms quickly by defining the forms in preferably JSON/YAML. The forms are flexible in usability and moves structural definitions out of Vue components and into an external file. **Although importing JSON config is usable and will do the same, YAML configs are less mouthful.**

# YAML File Structure

Example Form:

```yaml
# Create Post Form
---
post_name:
  label: Post Name
  type: input-trans
  required: true

post_slug:
  label: Slug
  required: true
  help: >
    A slug is the part of text in the URL that describes the post. It should only contain lowercase alphanumerical
    characters and hyphens for clarity.
```

This gets transformed eventually into this simplified HTML DOM representation:
```html
<div class="form-group row">
    <div class="col-12 col-sm-3 col-md-2">
        <label for="12-input" class="col-form-label">
            Post Name <span class="text-danger">*</span>
        </label>
    </div>
    <div class="col-12 col-sm-9 col-md-10">
        <div class="input-trans">
            <label for="15-lang-zh-TW">Chinese T.</label>
            <input id="15-lang-zh-TW" placeholder="Chinese T...." class="form-control">
            <label for="15-lang-en">English</label>
            <input id="15-lang-en" placeholder="English..." class="form-control">
        </div>
    </div>
</div>

<div class="form-group row">
    <div class="col-12 col-sm-3 col-md-2">
        <label for="22-input" class="col-form-label">
            Slug <span class="text-danger">*</span>
        </label>
    </div>
    <div class="col-12 col-sm-9 col-md-10">
        <input id="22-input" placeholder="Slug..." class="form-control">
        <div class="form-text small text-muted">
            <div class="omni-row-form-text text-muted">
                <p>
                    A slug is the part of text in the URL that describes the post. It should only contain
                    lowercase alphanumerical characters and hyphens for clarity.
                </p>
            </div>
        </div>
    </div>
</div>
```

The form is generated in order of item definition in YAML. Each field is **keyed** with preferably their **respectable names in the REST API requests**. For example: `post_name` is exactly the name required for the post update/store API.

# Fields

## Common Field Settings

```yaml
field_name:
  label: Label Text
  type: Field Type
  required: Whether the field is required
  disabled: If the field is disabled
  disabledUnless: Conditionally disabled
  disabledIf: Conditionally disabled
  showUnless: Conditionally show
  showIf: Conditionally disabled
  default: Default value
  transformer: Function that will transform the input value to a required format
  #can: Permission
  #role: Role
  #canAny: Permissions
  #hasAnyRole: Roles
  help: Markdown help
```

**NOTE**: `can`, `role`, `canAny`, `hasAnyRole` used to be included in the project for complete client-side rendering, and the logic was accomplished through VueX. However, I removed the logic prior to initial committing. This may or may not be added back in the future.

Any properties missing will be set into their default values. Any other properties defined here are passed down to their respective Vue components.

| Property | Data Type | Default | Description |
|---|---|---|---|
| label | `String` | `-Unset Label-` | The text displayed on the left of the input control, and sometimes on top |
| type | `String` | `text` | One of these: <ul><li>**text**: Basic text input</li><li>**input-trans**: Translated text. Languages are defined under `window`. Languages may be hidden.</li><li>**checkbox**: Checkbox</li><li>**select**: Select box</li><li>**editor-trans**: Text area translations with TinyMCE. Languages are same as input-trans</li><li>**date**: Date input with VueBootstrapDatetimePicker</li><li>**slot**: Not a field, but generates a place to insert Vue nodes</li><li>**group**: Not a field, but groups fields under a manageable section</li><li>**hardcoded**: Not displayed, but will be included in form value.</li></ul> |
| required | `Boolean` | `false` | If set to true, a red asterisk will appear on the right of the label. No validation is performed. |
| disabled | `Boolean` | `false` | If set to true, the field will be disabled |
| disabledUnless | `String` | `null` | The value is another field name. Will disable unless that field is evaluated to true. |
| disabledIf | `String` | `null` | The value is another field name. Will disable if that field is evaluated to true. |
| showUnless | `String` | `null` | The value is another field name. Will show unless that field is evaluated to true. |
| showIf | `String` | `null` | The value is another field name. Will show if that field is evaluated to true. |
| default | `any` | `null` | The default value of the input |
| transformer | `String` | `__identity` | The name of the function under the `transformers` prop of `OmniForm` to transform the input before returning the result. `__identity` is defined as `(i) => i` |
| ~can~ | `String` | `null` | Determines if the current user can see the field. The value is a permission name. |
| ~role~ | `String` | `null` | Determines if the current user can see the field. The value is a role name. |
| ~canAny~ | `String[]` | `null` | Determines if the current user can see the field. The value is a list of permission names. |
| ~hasAnyRole~ | `String[]` | `null` | Determines if the current user can see the field. The value is a list of role names. |
| help | `String` | `""` | The content of this property is parsed as Markdown to transform into HTML displayed under the field |

### Languages

These should be loaded before Vue OmniForm.

The following is an example language file. The `code` property does not need to be a legal code, and translated content is just sent under the defined `code` to the server as a JSON object. `hidden` only affects visibility.

```js
window.langs = [
  {
    code: 'zh-TW',
    name: 'Chinese T.',
    hidden: false,
  },
  {
    code: 'zh-CN',
    name: 'Chinese S.',
    hidden: true,
  },
  {
    code: 'en',
    name: 'English',
    hidden: false,
  },
];
```

## Groups

When a field has `type` as `group`.

| Property | Data Type | Default | Description |
|---|---|---|---|
| fields | `Field[]` | `undefined` | Children fields of this group. Format is the same as an OmniForm descriptor. |
| collapsible | `Boolean` | `false` | Whether the group may be collapsed. |
| defaultCollapsible | `Boolean` | `false` | Whether the group is collapsed by default. Requires `collapsible` to be set to `true` |

# Transformers

Transformers is an object of functions keyed by their names that is passed as the `transformers` prop to `OmniForm`. Transformers will by default have the following methods:

```javascript
const defaultTransformers = {
  __identity: (i) => i,                // This is default for fields
  mapId: (i) => i.map((j) => j.id),    // This is useful for select fields
};
```
