# py_documentor.py
  > py_documentor.py contains five different classes. The primary one is PyDocumentor, which uses the others.
  > PyDocumentor gives access to a console-based program that takes Python files and creates documentation for them using
  > class and function definitions and any available docstrings. To use, just run this module, or, create an instance of 
  > PyDocumentor and then call its export() method.
  > 
  > Extra information can be provided in the docstrings to help build better documentation.
 
  > :param name:, :return: both work only with functions and allow more information to be added about those items

  > :exclude: allows a module, class, or function to not be included in the documentation

  > :exclude_children: works for classes, prevents constants or methods from being documented

  > :exclude_methods [func1, func2...]: works for classes, allows specific methods to be excluded, or if no methods are
  > given, then all methods are excluded

  > :include_methods func1, func2...: only for a class, allows specific functions to be included despite an exclude_methods. 
  > This will also override and collect a private method even if that option is False.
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
    * [`Formatter.module_doc()`](#Formatter.module_doc)
    * [`Formatter.module_end()`](#Formatter.module_end)
    * [`Formatter.module_functions_title()`](#Formatter.module_functions_title)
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
    * [`PyDocumentor._analyze_function_docs()`](#PyDocumentor._analyze_function_docs) (static)
    * [`PyDocumentor._check_exclusion()`](#PyDocumentor._check_exclusion) (static)
    * [`PyDocumentor._file_writer()`](#PyDocumentor._file_writer) (static)
    * [`PyDocumentor._format_functions()`](#PyDocumentor._format_functions) (static)
    * [`PyDocumentor._get_exclusion()`](#PyDocumentor._get_exclusion) (static)
    * [`PyDocumentor._get_exclusion_level()`](#PyDocumentor._get_exclusion_level) (static)
    * [`PyDocumentor._get_inclusion()`](#PyDocumentor._get_inclusion) (static)
    * [`PyDocumentor._input_to_bool()`](#PyDocumentor._input_to_bool) (static)
    * [`PyDocumentor._is_method_excluded()`](#PyDocumentor._is_method_excluded) (static)
    * [`PyDocumentor._user_input()`](#PyDocumentor._user_input) (static)
    * [`PyDocumentor.__init__()`](#PyDocumentor.__init__)
    * [`PyDocumentor._collect_class_info()`](#PyDocumentor._collect_class_info)
    * [`PyDocumentor._collect_file_names()`](#PyDocumentor._collect_file_names)
    * [`PyDocumentor._collect_function_info()`](#PyDocumentor._collect_function_info)
    * [`PyDocumentor._collect_module_info()`](#PyDocumentor._collect_module_info)
    * [`PyDocumentor._get_user_options()`](#PyDocumentor._get_user_options)
    * [`PyDocumentor._import_modules()`](#PyDocumentor._import_modules)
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
    * ### Methods
      * #### <a name='Formatter.__init__'>__init__(self, options)</a>
        > Take in the user options from PyDocumentor to provide a way for things like adding css to each html file
        * `options`: a collection of all the user options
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
      * #### <a name='Formatter.function_doc'>function_doc(func_doc: str, indent=0)</a>
        > format the docstring of the function
        * `func_doc`: the docstring of the function
        * `indent` (optional): how much to indent
        * `return:` formatted docstring
      * #### <a name='Formatter.function_end'>function_end(indent=0)</a>
        > format the end of the function
        * `indent` (optional): how much to indent
        * `return:` formatted end of function
      * #### <a name='Formatter.function_parameters'>function_parameters(parameters: list, indent=0)</a>
        > format the parameters of the function each with their own docstring if it exists
        * `parameters`: the list of parameters of the function
        * `indent` (optional): how much to indent
        * `return:` formatted list of parameters
      * #### <a name='Formatter.function_return_parameter'>function_return_parameter(return_doc, indent=0)</a>
        > format the return parameter of the function
        * `return_doc`: the return parameters documentation
        * `indent` (optional): how much to indent
        * `return:` formatted return parameter
      * #### <a name='Formatter.function_signature'>function_signature(func_name: str, parameters: list, return_anno, prefix="", indent=0)</a>
        > format the function signature, typically calls general_function_signature()
        * `func_name`: the name of the function
        * `parameters`: the function's parameters
        * `return_anno`: the return annotation for the function
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` formatted signature of the function
      * #### <a name='Formatter.function_start'>function_start(indent=0)</a>
        > format the start of an individual function
        * `indent` (optional): how much to indent
        * `return:` formatted start of a function
      * #### <a name='Formatter.general_function_signature'>general_function_signature(func_name: str, parameters: list, return_anno=None) -> str</a>
        > The function signature used is the same no matter what format is being used. This generates that signature as 
        func_name(a, b, ..., x=3, y="2", *args, **kwargs)
        * `func_name`: the name of the function
        * `parameters`: a dictionary of the parameters of this function. Formatted as collected by
        PyDocumentor._collect_function_info()
        * `return_anno` (optional): the return annotation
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
      * #### <a name='Formatter.module_functions_title'>module_functions_title(prefix="", indent=0)</a>
        > format the title for the section containing any functions in the module, does not include ones in classes
        * `prefix` (optional): the parent's name
        * `indent` (optional): how much to indent
        * `return:` formatted title for the functions section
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
      * #### <a name='Formatter.top_of_file'>top_of_file(self) -> str</a>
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
    :include_methods _indentify:
    * ### Constants
      * <a name='MarkdownFormatter.FILE_EXT'>`FILE_EXT`</a> = ".md"
    * ### Methods
      * #### <a name='MarkdownFormatter._indentify'>_indentify(indent: int)</a>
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
      * #### <a name='PyDocumentor._analyze_function_docs'>_analyze_function_docs(doc: str) -> dict</a>
        > Analyze the doc string of a function and look for documentation for parameters and return values based on the
        same format that PyCharm uses.
        * `doc`: func.__doc__ from the function
        * `return:` a dictionary of parameter_name -> doc, also included are FUNCTION which includes the documentation 
        not about the parameters, and RETURN.
      * #### <a name='PyDocumentor._check_exclusion'>_check_exclusion(doc, exclusion: str) -> bool</a>
        > Check and see if this doc contains :exclusion: where exclusion is the parameter.
        * `doc`: the doc to see if the module/class/function is excluded
        * `exclusion`: the exclusion level to look for in exclude, exclude_children, exclude_methods
        * `return:` whether the correct pattern is found in doc based on exclusion
      * #### <a name='PyDocumentor._file_writer'>_file_writer(output_dir: str, data: dict, file_ext: str)</a>
        > Take the data and write it to output_dir
        * `output_dir`: the directory to write all the files in
        * `data`: a dict of {file_path: formatted_string}
        * `file_ext`: The file extension that the data is formatted for
      * #### <a name='PyDocumentor._format_functions'>_format_functions(out: list, ft, funcs: list, prefix: str, indent: int)</a>
        > Execute the proper Formatter function calls to add this block of functions to out
        * `out`: the list being used to collected all the formatted data
        * `ft`: the Formatter class to use to format the data
        * `funcs`: a list of the functions to format
        * `prefix`: the parent's name
        * `indent`: the indentation of this block of functions
      * #### <a name='PyDocumentor._get_exclusion'>_get_exclusion(doc)</a>
        > get a list of the excluded functions for a class if they are specified
        * `doc`: the doc to look through for excluded functions
        * `return:` a set of the names of the excluded functions, or False if exclude_methods not in doc, or True
        if it is in doc, but not methods are specified.
      * #### <a name='PyDocumentor._get_exclusion_level'>_get_exclusion_level(memb: dict) -> Union</a>
        > Get the broadest exclusion level in memb if there is one at all
        * `memb`: the module/class/function to see it it is excluded in some way
        * `return:` the broadest level of exclusion, or None
      * #### <a name='PyDocumentor._get_inclusion'>_get_inclusion(doc) -> set</a>
        > get a list of the included functions for a class if they are specified
        * `doc`: the doc to look through for included functions
        * `return:` a set of the names of the included functions
      * #### <a name='PyDocumentor._input_to_bool'>_input_to_bool(yes_no: str) -> bool</a>
        > Go from a yes/no response to a boolean
        * `yes_no`: a string of either y, yes, n, no
        * `return:` a boolean of True for y or yes, else False
      * #### <a name='PyDocumentor._is_method_excluded'>_is_method_excluded(name, included: set, exclude_children: bool, exclude_methods) -> bool</a>
        > Determine whether or not this method is excluded from a class.
        * `name`: the name of the method
        * `included`: a set containing the names of the included method for the class
        * `exclude_children`: whether or not all children are excluded for the class
        * `exclude_methods`: is True if all methods need to be excluded, False if no methods need excluded, or a set 
            with names of methods if only specific methods need excluded
        * `return:` a boolean of whether or not to exclude this method
      * #### <a name='PyDocumentor._user_input'>_user_input(prompt: str, error="", validator=None) -> str</a>
        > Get user input, if there is a validator given, then continue to collect input until the data is good
        * `prompt`: The prompt to output
        * `error` (optional): The error to show if there is a validator and it fails
        * `validator` (optional): A callable to use to make sure the data is in a valid format
        * `return:` the valid input
    * ### Methods
      * #### <a name='PyDocumentor.__init__'>__init__(self)</a>
        > Collect format options and needed file/folder locations. Then collect the data from those files.
      * #### <a name='PyDocumentor._collect_class_info'>_collect_class_info(self, cls) -> Union</a>
        > Inspect a class and get its methods, constants, static_methods, doc and name.
        * `return:` A dictionary of the collected data with the keys as shown below, or None if class is excluded
      * #### <a name='PyDocumentor._collect_file_names'>_collect_file_names(self)</a>
        > Collect all the file names for the modules that will have documentation created. If in folder_mode, then
        walk through the folder and all of its child folders recursively, collecting all Python files.
      * #### <a name='PyDocumentor._collect_function_info'>_collect_function_info(self, func: callable) -> Union</a>
        > Inspect and collect the data from a function. Get its name, documentation, and parameters.
        * `func`: The function to inspect and collect data on
        * `return:` A dictionary containing the keys shown below, or None if the function is excluded
      * #### <a name='PyDocumentor._collect_module_info'>_collect_module_info(self, mod) -> Union</a>
        > Inspect and collect data from the module given. Collect information from all of its classes and functions as
        well.
        * `mod`: the module to inspect and collect data from
        * `return:` a dictionary with the keys shown below, or None if the module is excluded
      * #### <a name='PyDocumentor._get_user_options'>_get_user_options(self)</a>
        > Collect options from the user that allows them to customize the output
      * #### <a name='PyDocumentor._import_modules'>_import_modules(self) -> list</a>
        > Go through all the file paths collected earlier and import those modules so that the information can be 
        collected on the modules
        * `return:` A list of all the imported modules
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