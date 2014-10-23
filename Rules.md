# Rules
 
In this document we present all the rules (implemented and not yet implemented) supported by `elvis`, along with the available configuration options for each one.

- [Line Length](#line-length)
- [No Tabs](#no-tabs)
- [Macro Names](#macro-names)
- [Macro Module Names](#macro-module-names)
- [Operator Spaces](#operator-spaces)
- [Nesting Level](#nesting-level)
- [God Modules](#god-modules)
- [No If Expression](#no-if-expression)
- [Invalid Dynamic Calls](#invalid-dynamic-calls)
- [Used Ignored Variable](#used-ignored-variable)
- [No Behavior Info](#no-behavior-info)
- [Module Naming Convention](#module-naming-convention)
- [State Record and Type](#state-record-and-type)
- [No Spec With Records](#no-spec-with-records)

## Implemented 

### Line Length

All lines should be no longer than `MaxLineLength`.

**Options**

- `MaxLineLength :: integer().`
  - Default `80`

**Example**

```erlang
{elvis_style, line_length, [80]}
```

### No Tabs

There should be no lines that contains tabs instead of spaces.

**Options**

- None.

**Example**

```erlang
{elvis_style, no_tabs, []}
```

### Macro Names

Macro names should only contains upper-case alphanumeric characters.

**Options**

- None.

**Example**

```erlang
{elvis_style, macro_names, []}
```

### Macro Module Names

Macros should not be used in dynamic calls, either in the module positions (i.e. `?MODULE:function_name()`) or the function position (i.e. `module_name:?FUNCTION()`).

**Options**

- None.

**Example**

```erlang
{elvis_style, macro_module_names, []}
```

### Operator Spaces

There should be a space in the position (e.g. `right` or `left`) of the operators specified. The operator can actually be any string, but the default configuration for this rule is 

**Options**

- `SpaceSpecs :: [{right | left, string()}].`
  - Default `[{right, ","}, {right, "++"}, {left, "++"}]`

**Example**

```erlang
{elvis_style, operator_spaces, [{right, ","}, {right, "++"}, {left, "++"}]}
```

### Nesting Level

There shouldn't be any nested expressions that exceed the limit specified in the configuration.

**Options**

- `MaxLevel :: integer().`
  - Default `[3]`

**Example**

```erlang
{elvis_style, nesting_level, [3]}
```

### God Modules

There shouldn't be any modules that export a number of functions greater than the limit specified in the configuration.

**Options**

- `MaxExportedFuns :: integer().`
  - Default `[25]`

**Example**

```erlang
{elvis_style, god_modules, [25]}
```

### No If Expression

If expression shouldn't be used anywhere.

**Options**

- None.

**Example**

```erlang
{elvis_style, no_if_expression, []}
```

### Invalid Dynamic Calls

### Used Ignored Variable

### No Behavior Info

### Module Naming Convention

### State Record and Type

### No Spec With Records

 


