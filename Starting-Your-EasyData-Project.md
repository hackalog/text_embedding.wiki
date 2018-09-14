Create your new environment (we will called it `my_project`) using cookiecutter:
<pre>
$ cookiecutter cookiecutter-easydata/ 
project_name [project_name]: <b>my_project</b> 
repo_name [my_project]:  <b>&#x21b5;</b>
module_name [src]: <b>&#x21b5;</b>
author_name [Your name (or your organization/company/team)]: <b>My Name</b>
description [A short description of the project.]: <b>This is my project description</b>
Select open_source_license:
1 - MIT
2 - BSD-2-Clause
3 - Apache
4 - CC0
5 - No license file
Choose from 1, 2, 3, 4, 5 [1]:  <b>&#x21b5;</b>
s3_bucket [[OPTIONAL] your-bucket-for-syncing-data (do not include 's3://')]: <b>&#x21b5;</b>
aws_profile [default]: <b>&#x21b5;</b>
Select virtualenv:
1 - conda
2 - virtualenv
Choose from 1, 2 [1]: <b>&#x21b5;</b>
Select python_interpreter:
1 - python3
2 - python
Choose from 1, 2 [1]: <b>&#x21b5;</b>

$ cd my_project
</pre>

Create a git repo:
```
git init
git add .
git commit -m 'initial cookiecutter-easydata template'
```

The first time you run the project, you will want to create a conda repo. By default, the easydata environment assumes the environment has the same name as your project
```
make create_environment
source activate my_project
```
If you ever need to add a new conda/pip dependency (and activate it):
* edit `environment.yml` with your editor of choice
* `make requirements`

Now Proceed to the [[EasyData Makefile Flow]].