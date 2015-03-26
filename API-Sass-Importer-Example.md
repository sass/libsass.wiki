## Example importer.c

```C
#include <stdio.h>
#include <string.h>
#include "sass_context.h"

struct Sass_Import** sass_importer(const char* url, const char* prev, void* cookie)
{
  struct Sass_Import** list = sass_make_import_list(2);
  const char* local = "local { color: green; }";
  const char* remote = "remote { color: red; }";
  list[0] = sass_make_import_entry("/tmp/styles.scss", strdup(local), 0);
  list[1] = sass_make_import_entry("http://www.example.com", strdup(remote), 0);
  return list;
}

int main( int argc, const char* argv[] )
{

  // get the input file from first argument or use default
  const char* input = argc > 1 ? argv[1] : "styles.scss";

  // create the file context and get all related structs
  struct Sass_File_Context* file_ctx = sass_make_file_context(input);
  struct Sass_Context* ctx = sass_file_context_get_context(file_ctx);
  struct Sass_Options* ctx_opt = sass_context_get_options(ctx);

  // create and register importer
  Sass_C_Import_Callback importer =
    sass_make_importer(sass_importer, 0);
  sass_option_set_importer(ctx_opt, importer);

  // context is set up, call the compile step now
  int status = sass_compile_file_context(file_ctx);

  // print the result or the error to the stdout
  if (status == 0) puts(sass_context_get_output_string(ctx));
  else puts(sass_context_get_error_message(ctx));

  // release allocated memory
  sass_delete_file_context(file_ctx);

  // exit status
  return status;

}
```

Compile importer.c

```bash
gcc -c importer.c -o importer.o
gcc -o importer importer.o -lsass
echo "@import 'foobar';" > importer.scss
./importer importer.scss
```

## Importer Behavior Examples

```C
struct Sass_Import** importer(const char* url, const char* prev, void* cookie) {
  // let libsass handle the import request
  return NULL;
}

struct Sass_Import** importer(const char* url, const char* prev, void* cookie) {
  // let libsass handle the request
  // swallows »@import "http://…"« pass-through
  // (arguably a bug)
  struct Sass_Import** list = sass_make_import_list(1);
  list[0] = sass_make_import_entry(url, 0, 0);
  return list;
}

struct Sass_Import** importer(const char* url, const char* prev, void* cookie) {
  // return an error to halt execution
  struct Sass_Import** list = sass_make_import_list(1);
  const char* message = "some error message";
  list[0] = sass_make_import_entry(url, 0, 0);
  sass_import_set_error(list[0], strdup(message), 0, 0);
  return list;
}

struct Sass_Import** importer(const char* url, const char* prev, void* cookie) {
  // let libsass load the file identifed by the importer
  struct Sass_Import** list = sass_make_import_list(1);
  list[0] = sass_make_import_entry("/tmp/file.scss", 0, 0);
  return list;
}

struct Sass_Import** importer(const char* url, const char* prev, void* cookie) {
  // completely hide the import
  // (arguably a bug)
  struct Sass_Import** list = sass_make_import_list(0);
  return list;
}

struct Sass_Import** importer(const char* url, const char* prev, void* cookie) {
  // completely hide the import
  // (arguably a bug)
  struct Sass_Import** list = sass_make_import_list(1);
  list[0] = sass_make_import_entry(0, 0, 0);
  return list;
}
```
