# py_documentor
  > py_documentor.py contains five different classes. The primary one is PyDocumentor, which uses the others.
  >PyDocumentor gives access to a console-based program that takes Python files and creates documentation for them using
  >class and function definitions and any available docstrings. To use, just run this module, or, create an instance of 
  >PyDocumentor and then call its export() method.
  >
  >Extra information can be provided in the docstrings to help build better documentation. 
  >:param name:, :return: both work only with functions and allow more information to be added about those items
  >:exclude: allows a module, class, or function to not be included in the documentation
  >:exclude_children:, :exclude_methods: both wory only for classes and allow all constants and methods, or just methods
  >to be excluded from the documentation
  >:include func1, func2...: only for a class, allows specific functions to be included despite an exclude_methods. This 
  >will also override and collect a private method even if that option is False.
### Table of Contents
  * [`py_documentor.Formatter`](#py_documentor.Formatter)
    * [`Formatter.FILE_EXT`](#Formatter.FILE_EXT)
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
    * [`Formatter.module_doc()`](#Formatter.module_doc)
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
  * [`py_documentor.MarkdownFormatter`](#py_documentor.MarkdownFormatter)
    * [`MarkdownFormatter.FILE_EXT`](#MarkdownFormatter.FILE_EXT)
    * [`MarkdownFormatter._indentify()`](#MarkdownFormatter._indentify)
  * [`py_documentor.PyDocumentor`](#py_documentor.PyDocumentor)
    * [`PyDocumentor.FORMATS`](#PyDocumentor.FORMATS)
    * [`PyDocumentor.HTML`](#PyDocumentor.HTML)
    * [`PyDocumentor.MARK_DOWN`](#PyDocumentor.MARK_DOWN)
    * [`PyDocumentor.display_overview()`](#PyDocumentor.display_overview)
    * [`PyDocumentor.export()`](#PyDocumentor.export)
  * [`py_documentor.UserOptions`](#py_documentor.UserOptions)
    * [`UserOptions.add_css_to_each_file`](#UserOptions.add_css_to_each_file)
    * [`UserOptions.advanced_mode`](#UserOptions.advanced_mode)
    * [`UserOptions.collect_private_methods`](#UserOptions.collect_private_methods)
    * [`UserOptions.directory`](#UserOptions.directory)
    * [`UserOptions.folder_mode`](#UserOptions.folder_mode)
    * [`UserOptions.output_directory`](#UserOptions.output_directory)
    * [`UserOptions.output_folder_name`](#UserOptions.output_folder_name)
    * [`UserOptions.output_format`](#UserOptions.output_format)
    * [`UserOptions.table_of_contents`](#UserOptions.table_of_contents)
  * ## <a name='py_documentor.Formatter'>class Formatter</a>
    > Basic class to provide a backbone for any format classes. Guarantees that all method calls work within
    PyDocumentor.export(), even if the individual format classes don't implement that specific method.
    * ### Constants
      * <a name='Formatter.FILE_EXT'>`FILE_EXT`</a> = ""
    * ### Static Methods
    * ### Methods
      * #### <a name='Formatter.class_body_end'>class_body_end(indent=0)</a>
        > format the end of the body of a class
        * `indent` (optional): how much to indent
        * `return:` formatted end of the body of a class
      * #### <a name='Formatter.class_body_start'>class_body_start(indent=0)</a>
        > format the start of the body of the class
        * `indent` (optional): how much to indent
        * `return:` formatted start of the body of the class
      * #### <a name='Formatter.class_constant'>class_constant(name, value, prefix="", indent=0)</a>
        > format a constant in a class
        * `name`: the name of the constant
        * `value`: the constants value
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` formatted constant
      * #### <a name='Formatter.class_constants_end'>class_constants_end(indent=0)</a>
        > format the end of the constants section
        * `indent` (optional): how much to indent
        * `return:` formatted end of the constants section
      * #### <a name='Formatter.class_constants_start'>class_constants_start(indent=0)</a>
        > format the start of the constants section of a class
        * `indent` (optional): how much to indent
        * `return:` formatted start of the constants section
      * #### <a name='Formatter.class_constants_title'>class_constants_title(prefix="", indent=0)</a>
        > format the title of the constants section for a class, typically just Constants
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` formatted title of the constants section
      * #### <a name='Formatter.class_doc'>class_doc(doc, indent=0)</a>
        > format the docstring of the class
        * `doc`: docstring of the class
        * `indent` (optional): how much to indent
        * `return:` formatted docstring of the class
      * #### <a name='Formatter.class_end'>class_end(indent=0)</a>
        > format the end of a class
        * `indent` (optional): how much to indent
        * `return:` formatted end of a class
      * #### <a name='Formatter.class_start'>class_start(indent=0)</a>
        > format the start of a class
        * `indent` (optional): how much to indent
        * `return:` formatted start of class
      * #### <a name='Formatter.class_title'>class_title(title, prefix="", indent=0)</a>
        > format the name of the class
        * `title`: the name of the class
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` formatted name/header/title of the class
      * #### <a name='Formatter.free_run'>free_run(self)</a>
        > Run at the beginning of the module, before anything is formatted.
      * #### <a name='Formatter.function_block_end'>function_block_end(indent=0)</a>
        > format the end of a group of functions
        * `indent` (optional): how much to indent
        * `return:` formatted end of a group of functions
      * #### <a name='Formatter.function_block_start'>function_block_start(indent=0)</a>
        > format the start of a group of functions
        * `indent` (optional): how much to indent
        * `return:` formatted start of a group of functions
      * #### <a name='Formatter.function_body_end'>function_body_end(indent=0)</a>
        > format the end of the body of the function
        * `indent` (optional): how much to indent
        * `return:` formatted end of the body of the function
      * #### <a name='Formatter.function_body_start'>function_body_start(indent=0)</a>
        > format the start of the body of a function where the doc and parameters go
        * `indent` (optional): how much to indent
        * `return:` formatted start of the body of a function
      * #### <a name='Formatter.function_doc'>function_doc(func_doc, indent=0)</a>
        > format the docstring of the function
        * `func_doc`: the docstring of the function
        * `indent` (optional): how much to indent
        * `return:` formatted docstring
      * #### <a name='Formatter.function_end'>function_end(indent=0)</a>
        > format the end of the function
        * `indent` (optional): how much to indent
        * `return:` formatted end of function
      * #### <a name='Formatter.function_parameters'>function_parameters(parameters, indent=0)</a>
        > format the parameters of the function each with their own docstring if it exists
        * `parameters`: the list of parameters of the function
        * `indent` (optional): how much to indent
        * `return:` formatted list of parameters
      * #### <a name='Formatter.function_return_parameter'>function_return_parameter(return_doc, indent=0)</a>
        > format the return parameter of the function
        * `return_doc`: the return parameters documentation
        * `indent` (optional): how much to indent
        * `return:` formatted return parameter
      * #### <a name='Formatter.function_signature'>function_signature(func_name, parameters, prefix="", indent=0)</a>
        > format the function signature, typically calls general_function_signature()
        * `func_name`: the name of the function
        * `parameters`: the function's parameters
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` formatted signature of the function
      * #### <a name='Formatter.function_start'>function_start(indent=0)</a>
        > format the start of an individual function
        * `indent` (optional): how much to indent
        * `return:` formatted start of a function
      * #### <a name='Formatter.general_function_signature'>general_function_signature(func_name, parameters)</a>
        > The function signature used is the same no matter what format is being used. This generates that signature as 
        func_name(a, b, ..., x=3, y="2", *args, **kwargs)
        * `func_name`: the name of the function
        * `parameters`: a dictionary of the parameters of this function. Formatted as collected by
        PyDocumentor._collect_function_info()
        * `return:` the function signature
      * #### <a name='Formatter.methods_title'>methods_title(prefix="", indent=0)</a>
        > format the title for the methods section in a class, typically Methods
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` formatted title for the methods section
      * #### <a name='Formatter.module_doc'>module_doc(doc, prefix="", indent=0)</a>
        > format the docstring for the module
        * `doc`: the doc for the module
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` the formatted docstring for the module
      * #### <a name='Formatter.module_end'>module_end(indent=0)</a>
        > Format the end of the body of the module
        * `indent` (optional): how much to indent
        * `return:` the formatted end of the body of the module
      * #### <a name='Formatter.module_start'>module_start(indent=0)</a>
        > Start the body of the module
        * `indent` (optional): how much to indent
        * `return:` the formatted start of the body of the module
      * #### <a name='Formatter.module_title'>module_title(title, prefix="", indent=0)</a>
        > Format the title/header of the module
        * `title`: the name of the module
        * `prefix` (optional): parent's name
        * `indent` (optional): how much to indent
        * `return:` the formatted title/header of the module
      * #### <a name='Formatter.static_function_title'>static_function_title(prefix="", indent=0)</a>
        > format the title of the static methods section in a class, typically Static Methods
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` formatted title of the static methods section
      * #### <a name='Formatter.table_of_contents_body_end'>table_of_contents_body_end(indent=0)</a>
        > format the end of the body of the table of contents
        * `indent` (optional): how much to indent
        * `return:` the formatted end of the body of the table of contents
      * #### <a name='Formatter.table_of_contents_body_start'>table_of_contents_body_start(indent=0)</a>
        > format the start of the body of the table of contents
        * `indent` (optional): how much to indent
        * `return:` the formatted start of the body of the table of contents
      * #### <a name='Formatter.table_of_contents_class'>table_of_contents_class(name, prefix="", indent=0)</a>
        > format the class for the table of contents
        * `name`: the name of the class
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` the formatted class
      * #### <a name='Formatter.table_of_contents_class_end'>table_of_contents_class_end(indent=0)</a>
        > format the end of a class in the table of contents
        * `indent` (optional): how much to indent
        * `return:` the formatted end of a class
      * #### <a name='Formatter.table_of_contents_class_start'>table_of_contents_class_start(indent=0)</a>
        > format the start of the body of a class in the table of contents, can be used to indent methods
        * `indent` (optional): how much to indent
        * `return:` the formatted start of the body of the class
      * #### <a name='Formatter.table_of_contents_constant'>table_of_contents_constant(name, prefix="", indent=0)</a>
        > format a constant/field for the table of contents
        * `name`: the name of the constant/field
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` the formatted constant/field
      * #### <a name='Formatter.table_of_contents_end'>table_of_contents_end(indent=0)</a>
        > format the end of the table of contents
        * `indent` (optional): how much to indent
        * `return:` the formatted end of the table of contents
      * #### <a name='Formatter.table_of_contents_function'>table_of_contents_function(name, static=False, prefix="", indent=0)</a>
        > format a function in the table of contents
        * `name`: the name of the function
        * `static` (optional): whether the function is static or not
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` the formatted function
      * #### <a name='Formatter.table_of_contents_start'>table_of_contents_start(indent=0)</a>
        > format the start of the table of contents
        * `indent` (optional): how much to indent
        * `return:` the formatted start of the table of contents
      * #### <a name='Formatter.table_of_contents_title'>table_of_contents_title(prefix="", indent=0)</a>
        > format the title of the table of contents, typically this is Table of Contents
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` the formatted title of the table of contents
      * #### <a name='Formatter.top_of_file'>top_of_file(self)</a>
        > Returns a string for the very top of the module file. This call happens right after free_run() is called
  * ## <a name='py_documentor.HtmlFormatter'>class HtmlFormatter</a>
    > An implementation of Formatter which formats everything in HTML. Look at the notes on Formatter for method specifics
    :exclude_methods:
    * ### Constants
      * <a name='HtmlFormatter.FILE_EXT'>`FILE_EXT`</a> = ".html"
  * ## <a name='py_documentor.MarkdownFormatter'>class MarkdownFormatter</a>
    > An implementation of Formatter which formats everything in Markdown. Look at the notes on Formatter for method 
    specifics
    :exclude_methods:
    :include _indentify:
    * ### Constants
      * <a name='MarkdownFormatter.FILE_EXT'>`FILE_EXT`</a> = ".md"
    * ### Methods
      * #### <a name='MarkdownFormatter._indentify'>_indentify(indent)</a>
        > Take the indent amount and convert it to space to properly indent
        * `indent`: the levels of indentation
        * `return:` two spaces for every level of indentation
  * ## <a name='py_documentor.PyDocumentor'>class PyDocumentor</a>
    > Collect and export documentation in the appropriate format for whatever modules are specified in the console-based
    interface. HTML and Markdown are both available as export formats.
    * ### Constants
      * <a name='PyDocumentor.FORMATS'>`FORMATS`</a> = [0, 1]
      * <a name='PyDocumentor.HTML'>`HTML`</a> = 0
      * <a name='PyDocumentor.MARK_DOWN'>`MARK_DOWN`</a> = 1
    * ### Static Methods
    * ### Methods
      * #### <a name='PyDocumentor.display_overview'>display_overview(self)</a>
        > Display the names of the modules collected and the classes in each
      * #### <a name='PyDocumentor.export'>export(self)</a>
        > Create an export directory, then create the correct Formatter and use it to call of the functions needed to
        format all of the collected data.
  * ## <a name='py_documentor.UserOptions'>class UserOptions</a>
    > Collect together all the user modifiable options in one class to provide easy access and a simple way to pass
    these parameters into the formatter's.
    * ### Constants
      * <a name='UserOptions.add_css_to_each_file'>`add_css_to_each_file`</a> = True
      * <a name='UserOptions.advanced_mode'>`advanced_mode`</a> = False
      * <a name='UserOptions.collect_private_methods'>`collect_private_methods`</a> = False
      * <a name='UserOptions.directory'>`directory`</a> = ""
      * <a name='UserOptions.folder_mode'>`folder_mode`</a> = False
      * <a name='UserOptions.output_directory'>`output_directory`</a> = ""
      * <a name='UserOptions.output_folder_name'>`output_folder_name`</a> = ""
      * <a name='UserOptions.output_format'>`output_format`</a> = None
      * <a name='UserOptions.table_of_contents'>`table_of_contents`</a> = True
    * ### Static Methods
    * ### Methods