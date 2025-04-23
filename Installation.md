Training plugins, programs and other related plugins may be installed directly from Moodle™ plugins database.

## Installation via git

1. Check out the latest LTS branch of Moodle 4.5.x
```shell
git clone -b MOODLE_405_STABLE https://github.com/moodle/moodle.git
cd moodle
```
2. Install required plugins
```shell
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-tool_mulib.git admin/tool/mulib
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-enrol_muprog.git enrol/muprog
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-tool_muprog.git admin/tool/muprog
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-block_muprog_my.git blocks/muprog_my
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-tool_mutrain.git admin/tool/mutrain
```
3. Install optional plugins
```shell
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-customfield_mutrain.git customfield/field/mutrain
git clone -b MOODLE_400_STABLE https://github.com/moodleworkplace/moodle-tool_certificate.git admin/tool/tool_certificate
git clone -b MOODLE_405_STABLE https://github.com/mutms/moodle-certificateelement_muprog.git admin/tool/certificate/element/muprog
```
4. Continue [standard installation](https://docs.moodle.org/405/en/Installing_Moodle)

## Install preview of MuTMS suite

__MuTMS__ is a fully open and free Training Management System, a suite of plugins and patches for Moodle™ LMS.

Early [preview](https://github.com/mutms/mutms), which includes multi-tenancy, programs, certifications and other plugins, is available on 
GitHub.
