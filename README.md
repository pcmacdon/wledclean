# wledclean
WLED Preset file cleaner to makes human readable/editable to fix instabilities in WLED

# Purpose
WLED, https://kno.wled.ge/, can destabilize over time as the number of prefixes grow.
Thats because repeated editing tends to introduce increasing bloat.

This script is used to:

 - Reduce size
 - Change to a one-prefix-per-line form
 - Eliminate redundant sequences

In my case, it reduced the prefix.json from 100K down to 9K.
This not only brought back stability, but it reduced the CPU overhead of the unit at runtime.

Most importantly the file can then be easily edited, by human beings.

You run it "./wledclean presets.json" and it outputs "presets_clean.json"

Enjoy
