`$ cookiecutter cookiecutter-easydata/`
`project_name [project_name]: `**`my_project`**
`repo_name [my_project]: `
`module_name [src]: `
`author_name [Your name (or your organization/company/team)]: `**`My Name`**
`description [A short description of the project.]: This is my project description`
```
Select open_source_license:
1 - MIT
2 - BSD-2-Clause
3 - Apache
4 - CC0
5 - No license file
Choose from 1, 2, 3, 4, 5 [1]: 
s3_bucket [[OPTIONAL] your-bucket-for-syncing-data (do not include 's3://')]: 
aws_profile [default]: 
Select virtualenv:
1 - conda
2 - virtualenv
Choose from 1, 2 [1]: 
Select python_interpreter:
1 - python3
2 - python
Choose from 1, 2 [1]: 
```


The first time you run the project, you will want to create a conda repo.

```
make create_environment
source activate {project_name}
```

If you ever need to add a new dependency
* edit `environment.yml`
* `make requirements`
```

```