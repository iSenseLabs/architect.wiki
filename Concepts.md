## How it Works

Architect provide editor to cover OpenCart MVC-ME (_Model View Controller - Modification Event_) in one sub-module; with access to all OpenCart API similiar to regular extension.

#### Admin

- Sub-module have unique identifier code used as part of filename and database entry identification.
- To help development, you can use [Codetags](#codetags) to represent OpenCart API which is unique to the sub-module like class name, model access etc.
- Each editor will be saved to respected file and database. See [On Save](#on-save) section for detailed information.
- Sub-module have basix options used to validate sub-module publish. This option **only** affecting `controller::index()`.
- To assign sub-module to layout, you need to assign it to OpenCart design layout.

#### Front

- Sub-module will show up on assigned layout once all filter evaluated to true.
- OpenCart will load Architect front module which will decide which sub-module `controller::index()` executed.
- The sub-module modification and events will work in their respective change outside the scope of assigned layout.

#### Information

- Modification and Event status following the sub-module status.
- For consistency, Modification and Event `code` always replaced with prefixed sub-module identifier.
- Empty editor or hidden editor will ensure no related file or database entry related to the editor created on save.

## On Save

| Editor        | Save Destination |
| ---           | --- |
| Controller    | catalog/controller/extension/architect/`arc101`.php
| Model         | catalog/model/extension/architect/`arc101`.php
| Template      | catalog/model/extension/architect/`arc101`.php
| Modification  | Database table `modification` with "code" identifier architect_`arc101`
| Event         | Database table `event` with "code" identifier architect_`arc101`  catalog/controller/extension/architect/event/`arc101`.php

## Codetags

| Tags                  | Example Replacement |
| ---                   | --- |
| {module_id}           | 50
| {identifier}          | arc101
| {author}              | admin
| {controller_class}    | ControllerExtensionArchitectarc101
| {model_class}         | ModelExtensionArchitectarc101
| {model_path}          | extension/architect/arc101
| {model_call}          | extension_architect_arc101
| {template_path}       | extension/architect/arc101
| {ocmod_name}          | Architect #50 - Sub-module name
| {ocmod_code}          | arc101
| {event_class}         | ControllerExtensionArchitectEventarc101
| {event_path}          | extension/architect/event/arc101
