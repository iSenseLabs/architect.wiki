**Table of Contents**

* [How it Works](#how-it-works)
* [On Save](#on-save)
* [Codetags](#codetags)

***

## How it Works

Architect provide editor to cover OpenCart MVC-ME (_Model View Controller - Modification Event_) in one sub-module; with access to all OpenCart API and work similar to regular extension.

#### Admin

- Sub-module have unique identifier code used as part of filename and database entry identification.
- Each editor will be saved to respected file and database. See [On Save](#on-save) section for detailed information.
- Sub-module have tab Options used to validate sub-module publish. This option **only** affecting `controller::index()`.
- To help development, you can use [Codetags](#codetags) to represent OpenCart API which is unique to the sub-module like class name, model access etc.
- Tab admin controller have special method `onSave()` and `onDelete()` as an internal hook for sub-module action.

#### Front

- To assign sub-module to pages, you need to assign it through OpenCart design layout.
- The sub-module will show up on assigned layout once all filter options (editor tab Options) evaluated to true.
- OpenCart will load Architect front module which will decide which sub-module `controller::index()` executed.
- The sub-module modification and events will work in their respective change outside the scope of assigned layout.

#### Information

- Modification and Event status following the sub-module status.
- For consistency, Modification and Event `code` always replaced with prefixed sub-module identifier.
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
| {ocmod_name}              | Architect #1 - Sub-module name
| {ocmod_code}              | `architect_arc101`
| {event_class}             | ControllerExtensionArchitectEvent`arc101`
| {event_path}              | extension/architect/event/`arc101`
| {admin_controller_class}  | ControllerExtensionArchitect`arc101`
