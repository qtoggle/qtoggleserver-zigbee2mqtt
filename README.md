 * [About](#about)
 * [Install](#install)
 * [Usage](#usage)
 * [Device Settings](#device-settings)

---


## About

This is an add-on for [qToggleServer](https://github.com/qtoggle/qtoggleserver).

It provides a [peripheral driver](https://github.com/qtoggle/qtoggleserver/wiki/Peripheral-Drivers) that exposes ports
for Zigbee devices controlled by [Zigbee2MQTT](https://www.zigbee2mqtt.io/).


## Install

If you run [qToggleOS](https://github.com/qtoggle/qtoggleos), follow [Setting Up Zigbee2MQTT on
qToggleOS](https://github.com/qtoggle/qtoggleserver-zigbee2mqtt/wiki/Setting-Up-Zigbee2MQTT-on-qToggleOS). It covers
the add-on, Mosquitto, Zigbee2MQTT, running more than one instance, and common pitfalls.

Otherwise, install the `qtoggleserver-zigbee2mqtt` package as shown in
[Add-ons](https://github.com/qtoggle/qtoggleserver/wiki/Add-ons#installation), then restart qToggleServer.


## Usage

In qToggleServer, open _Peripherals_, choose _Add Peripheral_ and pick _Zigbee2MQTT_ as the driver. The form describes
each field. See [Peripheral Drivers](https://github.com/qtoggle/qtoggleserver/wiki/Peripheral-Drivers) for more.


## Device Settings

The _Device Settings_ of the form hold static settings for some of the Zigbee devices. Each entry is for a device,
given by its friendly name, or for all the devices whose friendly names match a wildcard pattern, such as `lamp_*`. If
a device matches more entries, their settings are put together.

The names in parentheses are those from the _JSON_ view.


### State Property (`get_state_property`)

Some Zigbee devices won't allow obtaining the current state by doing a `get {"state": ""}`. Instead, they need one of
the specific properties to be requested, such as `get {"temperature": ""}`. This option allows setting the name of
this property. If set to `null`, disables querying for state. See
[zigbee2mqtt/FRIENDLY_NAME/get](https://www.zigbee2mqtt.io/guide/usage/mqtt_topics_and_messages.html#zigbee2mqtt-friendly-name-get)
for details.

 * type: `string`
 * default: `"state"`

### Properties as Ports (`force_port_properties`)

By default, exposed capabilities with category set to `config` or `diagnostic`, along with exposed options, will be
treated as attributes of the corresponding qToggle control port. This option allows specifying a list of property names
that will be associated to dedicated qToggle ports, regardless of their category (see
[zigbee2mqtt exposes](https://www.zigbee2mqtt.io/guide/usage/exposes.html#exposes) for details). Capability (property)
names are dot separated when they are part of a composite type (e.g. `color.hue`). Wildcards are also supported (e.g.
`color.*` will match all the properties inside the `color` composite type).

 * type: `[string]`
 * default: `[]`

### Properties as Attributes (`force_attribute_properties`)

By default, exposed capabilities with no category set will be treated as standalone qToggle ports. This option allows
specifying a list of property names that will become attributes of the corresponding control port, regardless of their
category (see
[zigbee2mqtt exposes](https://www.zigbee2mqtt.io/guide/usage/exposes.html#exposes) for details). Capability (property)
names are dot separated when they are part of a composite type (e.g. `color.hue`). Wildcards are also supported (e.g.
`color.*` will match all the properties inside the `color` composite type).

 * type: `[string]`
 * default: `[]`

### Renamed Properties (`rename_properties`)

Allows renaming the property names of exposed capabilities, regardless of whether they become standalone qToggle ports
or attributes of the corresponding control port. Each entry in the dictionary is a regex pattern that is matched
against the full dot-separated property path (e.g. `color.hue`), associated to a replacement string. The first
matching pattern wins. Group references (e.g. `\1`) are supported in the replacement string.

 * type: `{string: string}`
 * default: `{}`
