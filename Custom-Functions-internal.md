# Developer Documentation

Custom functions are internally represented by the `Sass_C_Function_Descriptor` struct.

## Sass_C_Function_Descriptor

```
struct Sass_C_Function_Descriptor {
  const char*     signature;
  Sass_C_Function function;
  void *cookie;
};
```

- `signature`: The function declaration, like `foo($bar,$baz)`
- `function`: Reference to the C function callback
- `cookie`: any pointer you want to attach

### signature

The signature defines how the function can be invoked (including the argument list).

### function

The callback function needs to be of the fallowing form:

```
union Sass_Value call_sass_function(const union Sass_Value s_args, void *cookie)
```

You can now assign this function as the callback for the function descriptor:

```
fn_descriptor.function = call_sass_function;
```

### cookie

The cookie can hold any pointer you want. In the `perl-libsass` implementation it holds the structure with the reference of the actual registered callback into the perl interpreter. Before that call `perl-libsass` will convert all `Sass_Values` to corresponding perl data types (so they can be used natively inside the perl interpretor). The callback can also return a `Sass_Value`. In `perl-libsass` the actual function returns a perl value, which has to converted before `libsass` can work with it again!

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