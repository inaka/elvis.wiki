# Rules
 
In this document we present all the rules (implemented and not yet implemented) supported by `elvis`, along with the available configuration options for each one.

- Implemented
  - Line Length
  - No Tabs
  - Macro Names
  - Macro Module Names
  - Operator Spaces

- Not Implemented
  - 

## Implemented 

### Line Length

All lines should be no longer than `MaxLineLength`.

**Options**

 - `MaxLineLength :: integer().`
   - Default `80`

### No Tabs

There should be no lines that contains tabs instead of spaces.

**Options**

- None.

### Macro Names

Macro names should only contains upper-case alphanumeric characters.

**Options**

- None.

### Macro Module Names

Macros should not be used in dynamic calls, either in the module positions (i.e. `?MODULE:function_name()`) or the function position (i.e. `module_name:?FUNCTION()`).

**Options**

- None.

### Operator Spaces

There should be a space in the position (e.g. `right` or `left`) of the operators specified. The operator can actually be any string, but the default configuration for this rule is 

**Options**

- `SpaceSpecs :: [{right | left, string()}].`
  - Default `[{right, ","}, {right, "++"}, {left, "++"}]`

## Not Implemented


 