**Table of Contents**

* [How it Works](#how-it-works)
* [On Save](#on-save)
* [Codetags](#codetags)

***

## How it Works

Architect provide editor to cover OpenCart MVC-ME (_Model View Controller - Modification Event_) in one sub-module which called a **Widget**; with access to all OpenCart API and work similar to regular extension.

#### Admin

- Each widget have a unique identifier code, used as part of filename and database entry identification.
- Each editor will be saved to respected file and database. See [On Save](#on-save) section for detailed information.
- The widget have tab Options used to validate widget the publish. This option **only** affecting `controller::index()`.
- To help development, you can use [Codetags](#codetags) to represent OpenCart API which is unique to the widget like class name, model access etc.
- Tab admin controller have special method `onSave()` and `onDelete()` as an internal widget action hook.

#### Front

- To assign widget to pages, you need to assign it through OpenCart design layout (like any other module).
- The widget will show up on assigned layout once all filter options (editor tab Options) evaluated to true.
- OpenCart will load Architect front module which will decide which widget `controller::index()` executed.
- The widget Modification and Events will work in their respective change outside the scope of assigned layout.

#### Information

- Modification and Event status following the widget status.
- For consistency, Modification and Event `code` always replaced with prefixed widget identifier.
- Empty editor or hidden editor will ensure no related file or database entry created on save.

## On Save

| Editor            | Save Destination |
| ---               | --- |
| Controller        | catalog/controller/extension/architect/`arc101`.php
| Model             | catalog/model/extension/architect/`arc101`.php
| Template          | catalog/model/extension/architect/`arc101`.php
| Modification      | Database table `modification` with "code" identifier `architect_arc101`
| Event             | Database table `event` with "code" identifier `architect_arc101`  catalog/controller/extension/architect/event/`arc101`.php
| Admin Controller  | admin/controller/extension/architect/`arc101`.php

## Codetags

| Tags                      | Example Replacement |
| ---                       | --- |
| {module_id}               | **1**
| {identifier}              | **arc101**
| {author}                  | admin
| {controller_class}        | ControllerExtensionArchitect`arc101`
| {model_class}             | ModelExtensionArchitect`arc101`
| {model_path}              | extension/architect/`arc101`
| {model_call}              | extension_architect_`arc101`
| {template_path}           | extension/architect/`arc101`
| {ocmod_name}              | Architect #1 - Widget name
| {ocmod_code}              | `architect_arc101`
| {event_class}             | ControllerExtensionArchitectEvent`arc101`
| {event_path}              | extension/architect/event/`arc101`
| {admin_controller_class}  | ControllerExtensionArchitect`arc101`
