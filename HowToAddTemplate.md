# How to add project templates
The plugin initially does not contain any pre-defined templates.
![Empty Wizard](https://github.com/USESystemEngineeringBV/cmake-eclipse-helper/blob/master/resources/screenshots/EmptyTemplateWizard.png) 

__NOTE:__ There are multiple eclipse plugins for CMake available to ensure that there will be no name clashes for the new project categories, we used __USE Technologies__ as the category name. You will find the wizard there.

In most cases this is also not required as nearly all [[cmake project can be imported|HowToImport]]. However, if you want to define a basic structure for your new projects to reduce repetitive tasks you can setup templates.

Just setup some files in a directory like the following:

![Sample Templates Directory](https://github.com/USESystemEngineeringBV/cmake-eclipse-helper/blob/master/resources/screenshots/templates_directory.png) 

The txt files describe the content and the according zip file to extract in the new project.

     name = Executable
     category = C++ CMake Project
     description = Template for CMake based C++ Executable Project
     file = exe_cpp.zip
     repl.___PROJECT_NAME___ = (.*)
     repl.___BIN_NAME___ = (.*)
     repl.___NAMESPACE___ = [^_]+(.*)

A little cryptic, but the last lines replace some patterns (in this example \_\_\_PROJECT_NAME\_\_\_, \_\_\_NAMESPACE\_\_\_ and \_\_\_BIN_NAME\_\_\_) based on the project name. This is completely optional, but in some cases it is very handy (to define targets etc.)

These patterns will be performed on file-names and file content, so most scenarios should be covered.

For the example above the wizard should now looks like the following:

![Empty Wizard](https://github.com/USESystemEngineeringBV/cmake-eclipse-helper/blob/master/resources/screenshots/TemplateWizard.png) 

Thus you can now create projects using the CMake Wizard.