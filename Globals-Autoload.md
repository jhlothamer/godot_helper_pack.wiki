## Overview
This autoload allows for the storing and retrieving of data by a key.  This data persists between scene loads and so can be used to pass data from one scene to another.

## Sample Usage

    Globals.set("key", "value")
    var value = Globals.get("key")

## Functions

### set(key, value)
Adds or replaces a value in the global dictionary.

### get(key)
Retrieves a value from the global dictionary.  If not found, return value is null.

### erase(key)
Removes value from global dictionary.

### clear()
Clears all values from global dictionary.
