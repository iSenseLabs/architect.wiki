**Table of Contents**

* [How to Use](#how-to-use)
* [Gist Collection](#gist-collection)
* [Creating Gist](#creating-gist)
    * [Create a widget](#create-a-widget)
    * [Gist Package](#gist-package)

***

## How to Use

<p align="center">
  <img src="img/architect-gist-package-list.png" alt="OpenCart Architect">
</p>

Gist is an easy method to share Architect widgets with others. To use a gist, click the **Insert** button in the Gist cards to create a new widget with predefined content from the Gist package.

A good ready-use Gist only required you to change the new opened Widget form status and save to use it.


## Gist Collection

Gist package collection available at [Gist branch](https://github.com/iSenseLabs/architect/tree/gist).

## Creating Gist

### Create a Widget

The first step to create a gist is to provide a working widget to distibute.

### Gist Package

- Create a new file at _system/config/architect/_`my_gist_pack.arcgist.xml`. The file extension must be **.arcgist.xml** in order to be recognized by Architect.
- The package information tags:
    - `<name>` - the Gist package name.
    - `<version>` - the Gist version, recommended to use SemVer.
    - `<author>` - the developer name.
    - `<link>` - the developer URL link.
    - `<note>` - added automatically to the Widget form note, maximum of 140 characters HTML tags stripped.
    - `<description>` - gist package description, showed up in the Gist listing. Maximum of 360 characters, HTML tags `a` and `p` allowed.
    - `<opencart>` - precise list of OpenCart supported by the Gist. The gist card show a warning if the Gist is not compatible with the site OpenCart version.
- The tab content in the widget editor represented its own tags name:
    - `<controller>`
    - `<model>`
    - `<template>`
    - `<modification>` - see [escape modification content](https://github.com/iSenseLabs/architect/wiki/Gists#escape-the-modification-content) to show the OcMod xml correctly.
    - `<event>`
    - `<admin_controller>`
    - `<option>` - JSON format of the options.
- Gist package example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<architect>
    <name>My Gist Package</name>
    <version>1.0.0</version>
    <author>iSenseLabs</author>
    <link>https://github.com/iSenseLabs/architect</link>

    <note>Added to note input on creating widget.</note>
    <description>Gist description, show up on the Gist list.</description>
    <image><![CDATA[data:image/png;base64,aW3s0m3...]]></image>
    <opencart>3.0.3.6, 3.0.3.3, ...</opencart>

    <controller><![CDATA[
// Controller tab content
]]></controller>

    <model><![CDATA[
// Model tab content
]]></model>

    <template><![CDATA[
// Template tab content
]]></template>

    <modification><![CDATA[
// Modification tab content
]]></modification>

    <event><![CDATA[
// Event tab content
]]></event>

    <admin_controller><![CDATA[
// Admin Controller tab content
]]></admin_controller>

    <option><![CDATA[
// Options in JSON format
{
    "customer_group": 1,
    "customer_group_ids": [0,1]
}]]></option>
</architect>
```

#### Escape the Modification Content
- Special case for the content of tab Modification. The OcMod content `]]>` substring need to be escaped in CDATA section by replacing it with `]]]]><![CDATA[>`. See the example below or you can check the `system/config/architect/alpha.arcgist.xml` as reference.

``` xml
<!-- Before -->
<file path="admin/view/template/common/header.tpl">
    <operation error="skip">
        <search><![CDATA[<ul class="nav pull-right">]]></search>
        <add position="after"><![CDATA[<li><a href="#">Arc Test #{module_id}</a></li>]]></add>
    </operation>
</file>

<!-- After -->
<file path="admin/view/template/common/header.tpl">
    <operation error="skip">
        <search><![CDATA[<ul class="nav pull-right">]]]]><![CDATA[></search>
        <add position="after"><![CDATA[<li><a href="#">Arc Test #{module_id}</a></li>]]]]><![CDATA[></add>
    </operation>
</file>
```
