**Table of Contents**

* [Dashboard](#dashboard)
* [Widget Editor](#widget-editor)
    * [General](#general)
    * [Controller](#controller)
    * [Model](#model)
    * [Template](#template)
    * [Modification](#modification)
    * [Event](#event)
    * [Admin Controller](#admin-controller)
    * [Options](#options)

***

## Dashboard

<p align="center">
  <img src="img/architect-widget-list.png" alt="OpenCart Architect">
</p>

When you visit the module setting, you will see the module dashboard which have the Manage, Gist and Help tabs.

You can start to insert new widget with **Insert** button on the top right; once saved, the module list will show up at Manage tab.

## Widget Editor

<p align="center">
  <img src="img/architect-widget-editor.png" alt="OpenCart architect editor interface">
</p>

> **Note:** The OpenCart API syntax used in the editor might be different depend on your OpenCart version.

### General
- **Name**, required widget name.
- **Note**,  only show up at widget listing.
- **Editor**, control the editor visibility.
- **Status**, widget status.

> **Important:**
> - When the editor is hidden (unchecked); editor content is preserved while related file, modification and event entry removed.
> - When the status is disabled; editor content and related file is preserved, modification status updated to disabled while event entry removed.

### Controller

- `Controller::index()` is default entry method when the widget assigned to page Layout (`Admin > Design > Layout`).
- Example of _Controller_ code with [codetags](https://github.com/iSenseLabs/architect/wiki/Concepts#codetags) placement.

```php
<?php
class {controller_class} extends Controller
{
    // $setting contain all widget setting
    public function index($setting = array())
    {
        $data = array();

        // Your code here..

        return $this->load->view('{template_path}', $data);
    }
}
```

### Model

- Example of _Model_ code with [codetags](https://github.com/iSenseLabs/architect/wiki/Concepts#codetags) placement.

```php
<?php
class {model_class} extends Model
{
    /**
     * How to use at controller:
     * $this->load->model('{model_path}');
     * $setting = $this->{model_call}->arcSetting();
     */
    public function arcSetting()
    {
        return $result = $this->db->query(
            "SELECT *
            FROM `" . DB_PREFIX . "setting`
            WHERE `code` = 'architect'"
        )->rows;
    }
}
```

### Template

- Example of _Template_ code with [codetags](https://github.com/iSenseLabs/architect/wiki/Concepts#codetags) placement.

```html
<div class="module architect arc-{module_id}">
    <div class="module-heading">
        <h3>...</h3>
    </div>
    <div class="module-body">
        ...
    </div>
</div>
<script>
// Your code here..
</script>
```

### Modification

- OpenCart Modification (OcMod) status follow the widget status.
- To apply OcMod manual _refresh_ is required at `Admin > Extension > Modifications`.
- Modification usage in OpenCart, please refer to Modification [documentation](https://github.com/opencart/opencart/wiki/Modification-System).
- Example of _OcMod_ code with [codetags](https://github.com/iSenseLabs/architect/wiki/Concepts#codetags) placement.

```xml
<?xml version="1.0" encoding="utf-8"?>
<modification>
    <name>{ocmod_name}</name>
    <version>1.0</version>
    <link>...</link>
    <author>{author}</author>
    <code>{ocmod_code}</code>

    <file path="...">
        <operation error="skip">
            <search><![CDATA[ ... ]]></search>
            <add position="after"><![CDATA[ ... ]]></add>
        </operation>
    </file>
</modification>
```

### Event

- When widget status is disabled, event entry will be removed from database.
- Event use _DocBlocks Annotation_ for the `trigger`, `action` and `order` setting.
- Event usage in OpenCart, please refer to Event [documentation](https://github.com/opencart/opencart/wiki/Events-System).
- Example of _Event_ code with [codetags](https://github.com/iSenseLabs/architect/wiki/Concepts#codetags) placement.

```php
<?php
class {event_class} extends Controller
{
    /**
     * @trigger catalog/controller/common/footer/before
     * @action  {event_path}/foo
     * @order   99
     */
    public function foo(&$route, &$data)
    {
        // Your code here..
    }
}

```


### Admin Controller

- Have a special method `onSave()` and `onDelete()` as an internal hook for widget action.
- Example of _Admin Controller_ code with [codetags](https://github.com/iSenseLabs/architect/wiki/Concepts#codetags) placement.

```php
<?php
class {admin_controller_class} extends Controller
{
    /**
     * Executed everytime the widget saved
     */
    public function onSave($setting = array())
    {
        // Your code here..
    }

    /**
     * Executed when widget deleted or Architect uninstalled
     */
    public function onDelete($setting = array())
    {
        // Your code here..
    }
}
```

### Options

When all options evaluated to true then widget entrance `controller::index()` will be executed. This options not affecting Model, Template, Modification or Event.

- **Customer Group**, check if customer belong to selected customer group.
- **Date Duration**, widget will be published in duration of the date.
