**Table of Contents**

* [How to Use](#how-to-use)
* [Creating Gists](#creating-gist)
    * [Create a widget](#create-a-widget)
    * [Gist Package](#gist-package)

***

## How to Use

<p align="center">
  <img src="img/architect_gist.png" alt="OpenCart Architect">
</p>

Gist is an easy method to share Architect widgets with others. To use a gist, click the **Insert** button in the Gist collection table which will create a new widget with predefined tab content from the Gist package.

## Creating Gists

### Create a Widget

The first step to create a gist is to provide a working widget to distibute.

### Gist Package

- Create a new file at _**system/config/architect/**_`my_gist_pack.arcgist.xml`. The file extension must be **.arcgist.xml** in order to be recognized by Architect.
- Provide image for the Gist package with the same name of your gist file in PNG at _**image/catalog/architect/**_`my_gist_pack.png`
- Gist package template:

```xml
<?xml version="1.0" encoding="utf-8"?>
<architect>
    <name>My Gist Package</name>
    <version>1.0.0</version>
    <author>iSenseLabs</author>
    <link>https://github.com/iSenseLabs/architect</link>

    <note>Added to note input on creating widget.</note>
    <description>Gist description, show up on the Gist list.</description>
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
// Escape the `]]>` with `]]]]><![CDATA[>`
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

#### Important Notes
- Architect Gist use one-to-one OpenCart compatibility check through `<opencart>` tags. You need to provide the list of exact OpenCart versions supported by the gist or the package will not show up on the Architect Gist list.
- Special case for the Modification tab content, you need to escape `]]>` substring in CDATA section by replacing it with `]]]]><![CDATA[>`. See the example below or you can use system/config/architect/`alpha.arcgist.xml` as reference.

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
