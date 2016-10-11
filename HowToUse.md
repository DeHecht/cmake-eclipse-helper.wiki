# How to use the plugin

## Setup a project
Any project (even existing projects or non cdt projects) can be setup to use the plugins CMake support. Just select CMake -> Setup in the Context menu.

![CMakeSetupContextMenu](https://github.com/USESystemEngineeringBV/cmake-eclipse-helper/blob/master/resources/screenshots/Import3.png)

Note: This context menu is currently only available in the C/C++ Projects and Navigator view.

## Select a toolchain for cross compiling
When invoking Setup the configured default toolchain will be used in case multiple toolchains have been setup. You can switch between the toolchains like shown in the following screenshot:

![SwitchToolchain](https://github.com/USESystemEngineeringBV/cmake-eclipse-helper/blob/master/resources/screenshots/cmake_toolchains_example.png)

The plugin will put the binaries in different directories, so switching the toolchain will not affect the binaries for the existing toolchain. [[Click here for information how to setup toolchains|HowToAddToolchain]]

## Switching the build type
By default, CMake provides multiple builtin build-types, like: "Release", "Debug", etc. these can be selected in a different context menu as shown below:

![SwitchToolchain](https://github.com/USESystemEngineeringBV/cmake-eclipse-helper/blob/master/resources/screenshots/cmake_buildconfigurations_open.png)

It is possible to alter the list in the preferences.

## The rest is up to you

You can [[define toolchains|HowToAddToolchain]] and [[add project wizard templates|HowToAddTemplate]] but the rest has to be defined within the CMakeLists.txt files.