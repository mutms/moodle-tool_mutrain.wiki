Training plugins, programs and other related plugins may be installed directly from Moodle™ plugins database.

## Installation from Moodle™ plugins database

1. Install Training points and Programs plugins:
    * https://moodle.org/plugins/tool_mutrain
    * https://moodle.org/plugins/tool_muprog
2. Install required dependencies:
    * https://moodle.org/plugins/tool_mulib
    * https://moodle.org/plugins/customfield_mutrain
    * https://moodle.org/plugins/enrol_muprog

## Installation via git

1. Check out the latest LTS branch of Moodle 4.5.x
```shell
git clone -b MOODLE_405_STABLE https://github.com/moodle/moodle.git
cd moodle
```
2. Check out Training points and Programs plugins
```shell
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-tool_mutrain.git admin/tool/mutrain
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-tool_muprog.git admin/tool/muprog
```
3. Check out required dependencies
```shell
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-tool_mulib.git admin/tool/mulib
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-customfield_mutrain.git customfield/field/mutrain
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-enrol_muprog.git enrol/muprog
```
4. Continue [standard installation](https://docs.moodle.org/405/en/Installing_Moodle)

## Install preview of MuTMS suite

__MuTMS__ is a fully open and free Training Management System, a suite of plugins and patches for Moodle™ LMS.

Early [preview](https://github.com/mutms/mutms), which includes multi-tenancy, programs, certifications and other plugins, is available on 
GitHub.
