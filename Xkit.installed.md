`XKit.installed`: helpers for dealing with installed extensions.

## Methods

### list
Returns an array of installed extensions

### check(extension_id)
Returns `true` if `extension_id` is installed.

### version(extension_id)
Returns the version of `extension_id`

### title(extension_id)
Returns the user-friendly title of `extension_id`

### icon(extension_id)
Returns the icon of `extension_id`

### css(extension_id)
Returns the stylesheet of `extension_id`

### description(extension_id)
Returns the description of `extension_id`

### developer(extension_id)
Returns the developer of `extension_id`

## Tips
* `XKit.installed` also contains private methods reserved for XKit only that should never be used in an extension.