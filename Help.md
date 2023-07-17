# Changing between variants

In HoneycombNG's @Resources folder; there are 3 .inc files `base.inc, base_clear.inc, and base_mono.inc` rename the mono or clear one to `base.inc` and click `Refresh all` in the Rainmeter menu to use it.

# Changing the size of all icons at once

In `base.inc` found in @Resources, you can change the `HoneycombSize=` setting to make them smaller or larger. Does not work well on the CPU and RAM meters.

# Changing colors of all icons

In `base.inc`; Some variables can be added to the [Variables] section to change the colors

- `IconColor=` - The color of the foreground icon
- `BaseColor=` - The color of the honeycomb base
- `ClearColor=` - The color of the clear honeycomb icon
- `ShadowColor=` - The color of the bottom of the honeycomb base
- `OverlayColor=` - The color of the overlay on the honeycomb base
- `IconGreyscale=` - Changes multicolored icons into grayscale when set to 1