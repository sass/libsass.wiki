# Developer Documentation

Custom functions are internally represented by the `Sass_C_Function_Descriptor` struct.

## Sass_C_Function_Descriptor

```
struct Sass_C_Function_Descriptor {
  const char*      signature;
  Sass_C_Function  function;
  void             *cookie;
};
```

- `signature`: The function declaration, like `foo($bar, $baz:1)`
- `function`:  Reference to the C function callback
- `cookie`:    any pointer you want to attach

### signature

The signature defines how the function can be invoked. It also declares which arguments are required and which are optional.  Required arguments will be enforced by libsass and a SASS error is thrown in the event a call as missing an argument. Optional arguments only need to be present when you want to overwrite the default value.

    foo($bar, $baz: 2)

In this example, `$bar` is required and will error if not passed. `$baz` is optional and the default value of it is 2. A call like `foo(10)` is therefore equal to `foo(10, 2)`, while `foo()` will produce an error.

### function

The callback function needs to be of the following form:

    union Sass_Value* call_sass_function(
        const union Sass_Value s_args, 
        void *cookie
    )

You can now assign this function as the callback for the function descriptor:

```
fn_descriptor.function = call_sass_function;
```

### cookie

The cookie can hold any pointer you want. In the `perl-libsass` implementation it holds the structure with the reference of the actual registered callback into the perl interpreter. Before that call `perl-libsass` will convert all `Sass_Values` to corresponding perl data types (so they can be used natively inside the perl interpretor). The callback can also return a `Sass_Value`. In `perl-libsass` the actual function returns a perl value, which has to be converted before `libsass` can work with it again!

## Sass_Values

```
union Sass_Value make_sass_boolean (int val);
union Sass_Value make_sass_number  (double val, const char* unit);
union Sass_Value make_sass_color   (double r, double g, double b, double a);
union Sass_Value make_sass_string  (const char* val);
union Sass_Value make_sass_list    (size_t len, enum Sass_Separator sep);
union Sass_Value make_sass_map     (size_t len);
union Sass_Value make_sass_null    ();
union Sass_Value make_sass_error   (const char* msg);

void free_sass_value (const union Sass_Value val);
```