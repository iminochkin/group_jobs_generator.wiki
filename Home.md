## Job hierarchy generator for Jenkins test server

### Introduction

Command line tool **group_jobs_generator.py** can be used for creation of any test jobs hierarchy on Jenkins server.

This hierarchy should be described in plain python file (see sample hierarchy in [test_groups.py](https://github.com/iminochkin/group_jobs_generator/blob/master/test_groups.py)).

### Install

Dependent libraries:

* python-jenkins

Jenkins plugins (Jenkins restart required):

* [Matrix Configuration Parameter Plugin](https://plugins.jenkins.io/matrix-combinations-parameter)
* [Conditional BuildStep](https://plugins.jenkins.io/conditional-buildstep)
* [Parameterized Trigger plugin](https://plugins.jenkins.io/parameterized-trigger)

Set Jenkins credentials in your [config.py](https://github.com/iminochkin/group_jobs_generator/blob/master/config.py) file.

### Usage

help: `python group_jobs_generator.py -h`

step1 (deploy template jobs from *.xml to Jenkins): `python group_jobs_generator.py sync_template_jobs`

step2 (generate test jobs hierarchy): `python group_jobs_generator.py sync_jobs`

Such jobs will be created by default:

![](https://lh5.googleusercontent.com/v0B5T91Y92vRbgaoFlQkbmSF-BECNWByulL-WCkjXFhkwJc_KsyWKLPxHPfdPPRuPYdwuvcasVqyNeI=w2918-h1986-rw)

![](https://lh4.googleusercontent.com/InUqVkWYLFR4U1ZRaS3Mcwj2R4Zw0sSZmsiq0U1cJWeWOJt_kFDUW7SVkQ0-Z40j_CXZLpA5xRrBmkI=w2918-h1986-rw)

In order to build your own hierarchy you should provide your own [test_groups.py](https://github.com/iminochkin/group_jobs_generator/blob/master/test_groups.py) module and set its name to **GROUPS_MAP_MODULE_NAME** variable in [config.py](https://github.com/iminochkin/group_jobs_generator/blob/master/config.py) file.

In order to set your own "run test" job change **SCENARIO_JOB_NAME** variable in [config.py](https://github.com/iminochkin/group_jobs_generator/blob/master/config.py) file.
