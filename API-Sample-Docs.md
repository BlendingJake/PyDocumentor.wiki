# py_documentor
### Table of Contents
  * [`py_documentor.Formatter`](#py_documentor.Formatter)
    * [`Formatter.FILE_EXT`](#Formatter.FILE_EXT)
    * [`Formatter.__init__()`](#Formatter.__init__)
    * [`Formatter.class_body_end()`](#Formatter.class_body_end)
    * [`Formatter.class_body_start()`](#Formatter.class_body_start)
    * [`Formatter.class_constant()`](#Formatter.class_constant)
    * [`Formatter.class_constants_end()`](#Formatter.class_constants_end)
    * [`Formatter.class_constants_start()`](#Formatter.class_constants_start)
    * [`Formatter.class_constants_title()`](#Formatter.class_constants_title)
    * [`Formatter.class_doc()`](#Formatter.class_doc)
    * [`Formatter.class_end()`](#Formatter.class_end)
    * [`Formatter.class_start()`](#Formatter.class_start)
    * [`Formatter.class_title()`](#Formatter.class_title)
    * [`Formatter.free_run()`](#Formatter.free_run)
    * [`Formatter.function_block_end()`](#Formatter.function_block_end)
    * [`Formatter.function_block_start()`](#Formatter.function_block_start)
    * [`Formatter.function_body_end()`](#Formatter.function_body_end)
    * [`Formatter.function_body_start()`](#Formatter.function_body_start)
    * [`Formatter.function_doc()`](#Formatter.function_doc)
    * [`Formatter.function_end()`](#Formatter.function_end)
    * [`Formatter.function_parameters()`](#Formatter.function_parameters)
    * [`Formatter.function_return_parameter()`](#Formatter.function_return_parameter)
    * [`Formatter.function_signature()`](#Formatter.function_signature)
    * [`Formatter.function_start()`](#Formatter.function_start)
    * [`Formatter.general_function_signature()`](#Formatter.general_function_signature)
    * [`Formatter.methods_title()`](#Formatter.methods_title)
    * [`Formatter.module_end()`](#Formatter.module_end)
    * [`Formatter.module_start()`](#Formatter.module_start)
    * [`Formatter.module_title()`](#Formatter.module_title)
    * [`Formatter.static_function_title()`](#Formatter.static_function_title)
    * [`Formatter.table_of_contents_body_end()`](#Formatter.table_of_contents_body_end)
    * [`Formatter.table_of_contents_body_start()`](#Formatter.table_of_contents_body_start)
    * [`Formatter.table_of_contents_class()`](#Formatter.table_of_contents_class)
    * [`Formatter.table_of_contents_class_end()`](#Formatter.table_of_contents_class_end)
    * [`Formatter.table_of_contents_class_start()`](#Formatter.table_of_contents_class_start)
    * [`Formatter.table_of_contents_constant()`](#Formatter.table_of_contents_constant)
    * [`Formatter.table_of_contents_end()`](#Formatter.table_of_contents_end)
    * [`Formatter.table_of_contents_function()`](#Formatter.table_of_contents_function)
    * [`Formatter.table_of_contents_start()`](#Formatter.table_of_contents_start)
    * [`Formatter.table_of_contents_title()`](#Formatter.table_of_contents_title)
    * [`Formatter.top_of_file()`](#Formatter.top_of_file)
  * [`py_documentor.HtmlFormatter`](#py_documentor.HtmlFormatter)
    * [`HtmlFormatter.FILE_EXT`](#HtmlFormatter.FILE_EXT)
    * [`HtmlFormatter.__init__()`](#HtmlFormatter.__init__)
    * [`HtmlFormatter.class_body_end()`](#HtmlFormatter.class_body_end)
    * [`HtmlFormatter.class_body_start()`](#HtmlFormatter.class_body_start)
    * [`HtmlFormatter.class_constant()`](#HtmlFormatter.class_constant)
    * [`HtmlFormatter.class_constants_end()`](#HtmlFormatter.class_constants_end)
    * [`HtmlFormatter.class_constants_start()`](#HtmlFormatter.class_constants_start)
    * [`HtmlFormatter.class_constants_title()`](#HtmlFormatter.class_constants_title)
    * [`HtmlFormatter.class_doc()`](#HtmlFormatter.class_doc)
    * [`HtmlFormatter.class_end()`](#HtmlFormatter.class_end)
    * [`HtmlFormatter.class_start()`](#HtmlFormatter.class_start)
    * [`HtmlFormatter.class_title()`](#HtmlFormatter.class_title)
    * [`HtmlFormatter.free_run()`](#HtmlFormatter.free_run)
    * [`HtmlFormatter.function_block_end()`](#HtmlFormatter.function_block_end)
    * [`HtmlFormatter.function_block_start()`](#HtmlFormatter.function_block_start)
    * [`HtmlFormatter.function_body_end()`](#HtmlFormatter.function_body_end)
    * [`HtmlFormatter.function_body_start()`](#HtmlFormatter.function_body_start)
    * [`HtmlFormatter.function_doc()`](#HtmlFormatter.function_doc)
    * [`HtmlFormatter.function_end()`](#HtmlFormatter.function_end)
    * [`HtmlFormatter.function_parameters()`](#HtmlFormatter.function_parameters)
    * [`HtmlFormatter.function_return_parameter()`](#HtmlFormatter.function_return_parameter)
    * [`HtmlFormatter.function_signature()`](#HtmlFormatter.function_signature)
    * [`HtmlFormatter.function_start()`](#HtmlFormatter.function_start)
    * [`HtmlFormatter.methods_title()`](#HtmlFormatter.methods_title)
    * [`HtmlFormatter.module_end()`](#HtmlFormatter.module_end)
    * [`HtmlFormatter.module_start()`](#HtmlFormatter.module_start)
    * [`HtmlFormatter.module_title()`](#HtmlFormatter.module_title)
    * [`HtmlFormatter.static_function_title()`](#HtmlFormatter.static_function_title)
    * [`HtmlFormatter.table_of_contents_body_end()`](#HtmlFormatter.table_of_contents_body_end)
    * [`HtmlFormatter.table_of_contents_body_start()`](#HtmlFormatter.table_of_contents_body_start)
    * [`HtmlFormatter.table_of_contents_class()`](#HtmlFormatter.table_of_contents_class)
    * [`HtmlFormatter.table_of_contents_class_end()`](#HtmlFormatter.table_of_contents_class_end)
    * [`HtmlFormatter.table_of_contents_class_start()`](#HtmlFormatter.table_of_contents_class_start)
    * [`HtmlFormatter.table_of_contents_constant()`](#HtmlFormatter.table_of_contents_constant)
    * [`HtmlFormatter.table_of_contents_end()`](#HtmlFormatter.table_of_contents_end)
    * [`HtmlFormatter.table_of_contents_function()`](#HtmlFormatter.table_of_contents_function)
    * [`HtmlFormatter.table_of_contents_start()`](#HtmlFormatter.table_of_contents_start)
    * [`HtmlFormatter.table_of_contents_title()`](#HtmlFormatter.table_of_contents_title)
    * [`HtmlFormatter.top_of_file()`](#HtmlFormatter.top_of_file)
  * [`py_documentor.MarkdownFormatter`](#py_documentor.MarkdownFormatter)
    * [`MarkdownFormatter.FILE_EXT`](#MarkdownFormatter.FILE_EXT)
    * [`MarkdownFormatter._indentify()`](#MarkdownFormatter._indentify)
    * [`MarkdownFormatter.class_constant()`](#MarkdownFormatter.class_constant)
    * [`MarkdownFormatter.class_constants_title()`](#MarkdownFormatter.class_constants_title)
    * [`MarkdownFormatter.class_doc()`](#MarkdownFormatter.class_doc)
    * [`MarkdownFormatter.class_title()`](#MarkdownFormatter.class_title)
    * [`MarkdownFormatter.function_doc()`](#MarkdownFormatter.function_doc)
    * [`MarkdownFormatter.function_parameters()`](#MarkdownFormatter.function_parameters)
    * [`MarkdownFormatter.function_return_parameter()`](#MarkdownFormatter.function_return_parameter)
    * [`MarkdownFormatter.function_signature()`](#MarkdownFormatter.function_signature)
    * [`MarkdownFormatter.methods_title()`](#MarkdownFormatter.methods_title)
    * [`MarkdownFormatter.module_title()`](#MarkdownFormatter.module_title)
    * [`MarkdownFormatter.static_function_title()`](#MarkdownFormatter.static_function_title)
    * [`MarkdownFormatter.table_of_contents_class()`](#MarkdownFormatter.table_of_contents_class)
    * [`MarkdownFormatter.table_of_contents_constant()`](#MarkdownFormatter.table_of_contents_constant)
    * [`MarkdownFormatter.table_of_contents_function()`](#MarkdownFormatter.table_of_contents_function)
    * [`MarkdownFormatter.table_of_contents_title()`](#MarkdownFormatter.table_of_contents_title)
  * [`py_documentor.PyDocumentor`](#py_documentor.PyDocumentor)
    * [`PyDocumentor.FORMATS`](#PyDocumentor.FORMATS)
    * [`PyDocumentor.HTML`](#PyDocumentor.HTML)
    * [`PyDocumentor.MARK_DOWN`](#PyDocumentor.MARK_DOWN)
    * [`PyDocumentor._analyze_function_docs()`](#PyDocumentor._analyze_function_docs) (static)
    * [`PyDocumentor._file_writer()`](#PyDocumentor._file_writer) (static)
    * [`PyDocumentor._format_functions()`](#PyDocumentor._format_functions) (static)
    * [`PyDocumentor._input_to_bool()`](#PyDocumentor._input_to_bool) (static)
    * [`PyDocumentor._user_input()`](#PyDocumentor._user_input) (static)
    * [`PyDocumentor.__init__()`](#PyDocumentor.__init__)
    * [`PyDocumentor._collect_class_info()`](#PyDocumentor._collect_class_info)
    * [`PyDocumentor._collect_file_names()`](#PyDocumentor._collect_file_names)
    * [`PyDocumentor._collect_function_info()`](#PyDocumentor._collect_function_info)
    * [`PyDocumentor._collect_module_info()`](#PyDocumentor._collect_module_info)
    * [`PyDocumentor._get_user_options()`](#PyDocumentor._get_user_options)
    * [`PyDocumentor._import_modules()`](#PyDocumentor._import_modules)
    * [`PyDocumentor.export()`](#PyDocumentor.export)
  * [`py_documentor.UserOptions`](#py_documentor.UserOptions)
    * [`UserOptions.__init__()`](#UserOptions.__init__)
  * ## <a name='py_documentor.Formatter'>class Formatter</a>
    > 
    * ### Constants
      * <a name='Formatter.FILE_EXT'>`FILE_EXT`</a> = ""
    * ### Methods
      * #### <a name='Formatter.__init__'>__init__(self, options)</a>
        > 
        * `options`: 
      * #### <a name='Formatter.class_body_end'>class_body_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.class_body_start'>class_body_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.class_constant'>class_constant(name, value, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `value`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.class_constants_end'>class_constants_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.class_constants_start'>class_constants_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.class_constants_title'>class_constants_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.class_doc'>class_doc(doc, indent=0)</a>
        > 
        * `doc`: 
        * `indent` (optional): 
      * #### <a name='Formatter.class_end'>class_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.class_start'>class_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.class_title'>class_title(title, prefix="", indent=0)</a>
        > 
        * `title`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.free_run'>free_run(self)</a>
        > 
      * #### <a name='Formatter.function_block_end'>function_block_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.function_block_start'>function_block_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.function_body_end'>function_body_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.function_body_start'>function_body_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.function_doc'>function_doc(func_doc, indent=0)</a>
        > 
        * `func_doc`: 
        * `indent` (optional): 
      * #### <a name='Formatter.function_end'>function_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.function_parameters'>function_parameters(parameters, indent=0)</a>
        > 
        * `parameters`: 
        * `indent` (optional): 
      * #### <a name='Formatter.function_return_parameter'>function_return_parameter(return_doc, indent=0)</a>
        > 
        * `return_doc`: 
        * `indent` (optional): 
      * #### <a name='Formatter.function_signature'>function_signature(func_name, parameters, prefix="", indent=0)</a>
        > 
        * `func_name`: 
        * `parameters`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.function_start'>function_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.general_function_signature'>general_function_signature(func_name, parameters)</a>
        > 
        * `func_name`: 
        * `parameters`: 
      * #### <a name='Formatter.methods_title'>methods_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.module_end'>module_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.module_start'>module_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.module_title'>module_title(title, prefix="", indent=0)</a>
        > 
        * `title`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.static_function_title'>static_function_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_body_end'>table_of_contents_body_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_body_start'>table_of_contents_body_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_class'>table_of_contents_class(name, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_class_end'>table_of_contents_class_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_class_start'>table_of_contents_class_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_constant'>table_of_contents_constant(name, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_end'>table_of_contents_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_function'>table_of_contents_function(name, static=False, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `static` (optional): 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_start'>table_of_contents_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='Formatter.table_of_contents_title'>table_of_contents_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='Formatter.top_of_file'>top_of_file(self)</a>
        > 
  * ## <a name='py_documentor.HtmlFormatter'>class HtmlFormatter</a>
    > 
    * ### Constants
      * <a name='HtmlFormatter.FILE_EXT'>`FILE_EXT`</a> = ".html"
    * ### Methods
      * #### <a name='HtmlFormatter.__init__'>__init__(self, options)</a>
        > 
        * `options`: 
      * #### <a name='HtmlFormatter.class_body_end'>class_body_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.class_body_start'>class_body_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.class_constant'>class_constant(name, value, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `value`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.class_constants_end'>class_constants_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.class_constants_start'>class_constants_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.class_constants_title'>class_constants_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.class_doc'>class_doc(doc, indent=0)</a>
        > 
        * `doc`: 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.class_end'>class_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.class_start'>class_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.class_title'>class_title(title, prefix="", indent=0)</a>
        > 
        * `title`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.free_run'>free_run(self)</a>
        > 
      * #### <a name='HtmlFormatter.function_block_end'>function_block_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.function_block_start'>function_block_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.function_body_end'>function_body_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.function_body_start'>function_body_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.function_doc'>function_doc(func_doc, indent=0)</a>
        > 
        * `func_doc`: 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.function_end'>function_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.function_parameters'>function_parameters(parameters, indent=0)</a>
        > 
        * `parameters`: 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.function_return_parameter'>function_return_parameter(return_doc, indent=0)</a>
        > 
        * `return_doc`: 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.function_signature'>function_signature(func_name, parameters, prefix="", indent=0)</a>
        > 
        * `func_name`: 
        * `parameters`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.function_start'>function_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.methods_title'>methods_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.module_end'>module_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.module_start'>module_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.module_title'>module_title(title, prefix="", indent=0)</a>
        > 
        * `title`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.static_function_title'>static_function_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_body_end'>table_of_contents_body_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_body_start'>table_of_contents_body_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_class'>table_of_contents_class(name, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_class_end'>table_of_contents_class_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_class_start'>table_of_contents_class_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_constant'>table_of_contents_constant(name, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_end'>table_of_contents_end(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_function'>table_of_contents_function(name, static=False, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `static` (optional): 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_start'>table_of_contents_start(indent=0)</a>
        > 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.table_of_contents_title'>table_of_contents_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='HtmlFormatter.top_of_file'>top_of_file(self)</a>
        > 
  * ## <a name='py_documentor.MarkdownFormatter'>class MarkdownFormatter</a>
    > 
    * ### Constants
      * <a name='MarkdownFormatter.FILE_EXT'>`FILE_EXT`</a> = ".md"
    * ### Methods
      * #### <a name='MarkdownFormatter._indentify'>_indentify(indent)</a>
        > 
        * `indent`: 
      * #### <a name='MarkdownFormatter.class_constant'>class_constant(name, value, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `value`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.class_constants_title'>class_constants_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.class_doc'>class_doc(doc, indent=0)</a>
        > 
        * `doc`: 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.class_title'>class_title(title, prefix="", indent=0)</a>
        > 
        * `title`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.function_doc'>function_doc(func_doc, indent=0)</a>
        > 
        * `func_doc`: 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.function_parameters'>function_parameters(parameters, indent=0)</a>
        > 
        * `parameters`: 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.function_return_parameter'>function_return_parameter(return_doc, indent=0)</a>
        > 
        * `return_doc`: 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.function_signature'>function_signature(func_name, parameters, prefix="", indent=0)</a>
        > 
        * `func_name`: 
        * `parameters`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.methods_title'>methods_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.module_title'>module_title(title, prefix="", indent=0)</a>
        > 
        * `title`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.static_function_title'>static_function_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.table_of_contents_class'>table_of_contents_class(name, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.table_of_contents_constant'>table_of_contents_constant(name, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.table_of_contents_function'>table_of_contents_function(name, static=False, prefix="", indent=0)</a>
        > 
        * `name`: 
        * `static` (optional): 
        * `prefix` (optional): 
        * `indent` (optional): 
      * #### <a name='MarkdownFormatter.table_of_contents_title'>table_of_contents_title(prefix="", indent=0)</a>
        > 
        * `prefix` (optional): 
        * `indent` (optional): 
  * ## <a name='py_documentor.PyDocumentor'>class PyDocumentor</a>
    > 
    * ### Constants
      * <a name='PyDocumentor.FORMATS'>`FORMATS`</a> = [0, 1]
      * <a name='PyDocumentor.HTML'>`HTML`</a> = 0
      * <a name='PyDocumentor.MARK_DOWN'>`MARK_DOWN`</a> = 1
    * ### Static Methods
      * #### <a name='PyDocumentor._analyze_function_docs'>_analyze_function_docs(doc)</a>
        > Analyze the doc string of a function and look for documentation for parameters and return values based on the
        same format that PyCharm uses.
        * `doc`: func.__doc__ from the function
        * return: a dictionary of parameter_name -> doc, also included are FUNCTION which includes the documentation 
        not about the parameters, and RETURN.
      * #### <a name='PyDocumentor._file_writer'>_file_writer(output_dir, data, file_ext)</a>
        > Take the data and write it to output_dir
        * `output_dir`: the directory to write all the files in
        * `data`: a dict of {file_path: formatted_string}
        * `file_ext`: The file extension that the data is formatted for
      * #### <a name='PyDocumentor._format_functions'>_format_functions(out, ft, funcs, prefix, indent)</a>
        > Execute the proper Formatter function calls to add this block of functions to out
        * `out`: the list being used to collected all the formatted data
        * `ft`: the Formatter class to use to format the data
        * `funcs`: a list of the functions to format
        * `prefix`: the name of the parent module for links
        * `indent`: the indentation of this block of functions
      * #### <a name='PyDocumentor._input_to_bool'>_input_to_bool(yes_no)</a>
        > Go from a yes/no response to a boolean
        * `yes_no`: a string of either y, yes, n, no
        * return: a boolean of True for y or yes, else False
      * #### <a name='PyDocumentor._user_input'>_user_input(prompt, error="", validator=None)</a>
        > Get user input, if there is a validator given, then continue to collect input until the data is good
        * `prompt`: The prompt to output
        * `error` (optional): The error to show if there is a validator and it fails
        * `validator` (optional): A callable to use to make sure the data is in a valid format
        * return: the valid input
    * ### Methods
      * #### <a name='PyDocumentor.__init__'>__init__(self)</a>
        > Collect format options and needed file/folder locations. Then collect the data from those files.
      * #### <a name='PyDocumentor._collect_class_info'>_collect_class_info(self, cls)</a>
        > Inspect a class and get its methods, constants, static_methods, doc and name.
        * return: A dictionary of the collected data with the keys as shown below
      * #### <a name='PyDocumentor._collect_file_names'>_collect_file_names(self)</a>
        > Collect all the file names for the modules that will have documentation created. If in folder_mode, then
        walk through the folder and all of its child folders recursively, collecting all Python files.
      * #### <a name='PyDocumentor._collect_function_info'>_collect_function_info(self, func)</a>
        > Inspect and collect the data from a function. Get its name, documentation, and parameters.
        * `func`: The function to inspect and collect data on
        * return: A dictionary containing the keys shown below
      * #### <a name='PyDocumentor._collect_module_info'>_collect_module_info(self, mod)</a>
        > Inspect and collect data from the module given. Collect information from all of its classes and functions as
        well.
        * `mod`: the module to inspect and collect data from
        * return: a dictionary with the keys shown below
      * #### <a name='PyDocumentor._get_user_options'>_get_user_options(self)</a>
        > Collect options from the user that allows them to customize the output
      * #### <a name='PyDocumentor._import_modules'>_import_modules(self)</a>
        > Go through all the file paths collected earlier and import those modules so that the information can be 
        collected on the modules
        * return: A list of all the imported modules
      * #### <a name='PyDocumentor.export'>export(self)</a>
        > Create an export directory, then create the correct Formatter and use it to call of the functions needed to
        format all of the collected data.
  * ## <a name='py_documentor.UserOptions'>class UserOptions</a>
    > 
    * ### Methods
      * #### <a name='UserOptions.__init__'>__init__(self)</a>
        > 