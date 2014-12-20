## Example from [`perl-libsass`] [1]

### init_sass_options
```C
SV** input_path_sv          = hv_fetchs(perl_options, "input_path",           false);
SV** output_path_sv         = hv_fetchs(perl_options, "output_path",          false);
SV** output_style_sv        = hv_fetchs(perl_options, "output_style",         false);
SV** source_comments_sv     = hv_fetchs(perl_options, "source_comments",      false);
SV** omit_source_map_sv     = hv_fetchs(perl_options, "omit_source_map",      false);
SV** omit_source_map_url_sv = hv_fetchs(perl_options, "omit_source_map_url",  false);
SV** source_map_contents_sv = hv_fetchs(perl_options, "source_map_contents",  false);
SV** source_map_embed_sv    = hv_fetchs(perl_options, "source_map_embed",     false);
SV** include_paths_sv       = hv_fetchs(perl_options, "include_paths",        false);
SV** precision_sv           = hv_fetchs(perl_options, "precision",            false);
SV** image_path_sv          = hv_fetchs(perl_options, "image_path",           false);
SV** source_map_file_sv     = hv_fetchs(perl_options, "source_map_file",      false);
SV** sass_functions_sv      = hv_fetchs(perl_options, "sass_functions",       false);
SV** importer_sv            = hv_fetchs(perl_options, "importer",             false);

if (input_path_sv)          sass_option_set_input_path          (sass_options, safe_svpv(*input_path_sv, ""));
if (output_path_sv)         sass_option_set_output_path         (sass_options, safe_svpv(*output_path_sv, ""));
if (output_style_sv)        sass_option_set_output_style        (sass_options, SvUV(*output_style_sv));
if (source_comments_sv)     sass_option_set_source_comments     (sass_options, SvTRUE(*source_comments_sv));
if (omit_source_map_sv)     sass_option_set_omit_source_map_url (sass_options, SvTRUE(*omit_source_map_sv));
if (omit_source_map_url_sv) sass_option_set_omit_source_map_url (sass_options, SvTRUE(*omit_source_map_url_sv));
if (source_map_contents_sv) sass_option_set_source_map_contents (sass_options, SvTRUE(*source_map_contents_sv));
if (source_map_embed_sv)    sass_option_set_source_map_embed    (sass_options, SvTRUE(*source_map_embed_sv));
if (include_paths_sv)       sass_option_set_include_path        (sass_options, safe_svpv(*include_paths_sv, ""));
if (precision_sv)           sass_option_set_precision           (sass_options, SvUV(*precision_sv));
if (image_path_sv)          sass_option_set_image_path          (sass_options, safe_svpv(*image_path_sv, ""));
if (source_map_file_sv)     sass_option_set_source_map_file     (sass_options, safe_svpv(*source_map_file_sv, ""));

if (importer_sv) { sass_option_set_importer(sass_options, sass_make_importer(sass_importer, *importer_sv)); }
```

### compile_sass_file 

```C
struct Sass_File_Context* file_ctx = sass_make_file_context(input_path);
struct Sass_Context* ctx = sass_file_context_get_context(file_ctx);
struct Sass_Options* ctx_opt = sass_context_get_options(ctx);
SV* err = init_sass_options(ctx_opt, options);
if (!SvTRUE(err)) {
  struct Sass_Compiler* compiler = sass_make_file_compiler(file_ctx);
  sass_compiler_parse(compiler);
  sass_compiler_execute(compiler);
  sass_delete_compiler(compiler);
}
finalize_sass_context(ctx, RETVAL, err);
sass_delete_file_context(file_ctx);
```

Or if you only want to query `included_files`:

```C
struct Sass_File_Context* file_ctx = sass_make_file_context(input_path);
struct Sass_Context* ctx = sass_file_context_get_context(file_ctx);
struct Sass_Options* ctx_opt = sass_context_get_options(ctx);
SV* err = init_sass_options(ctx_opt, options);
if (!SvTRUE(err)) {
  struct Sass_Compiler* compiler = sass_make_file_compiler(file_ctx);
  sass_compiler_parse(compiler);
  // included_files is already available
  char** included_files = sass_context_get_included_files(ctx);
  // sass_compiler_execute(compiler);
  sass_delete_compiler(compiler);
}
finalize_sass_context(ctx, RETVAL, err);
sass_delete_file_context(file_ctx);
```

### sass_importer

```C
struct Sass_Import** sass_importer(const char* url, const char* prev, void* cookie)
{
  // prev is the last import from which we are called
  struct Sass_Import** incs = sass_make_import_list(2);
  incs[0] = sass_make_import_entry("virtual.scss", strdup(source), 0);
  incs[1] = sass_make_import_entry("include.scss", 0, 0);
  return incs;
}
```

[1]: https://github.com/sass/perl-libsass/blob/api/c-interface/lib/CSS/Sass.xs#L465
