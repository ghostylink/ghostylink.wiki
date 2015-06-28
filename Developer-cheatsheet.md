Some useful command for the project contributors
#Generating code
#Managing dData base
#Git
#Tests
```bash
./vendor/bin/phpunit [--group Unit|Functional] [--filter MyTest]
```
Welcome to the ghostylink wiki!

# HowTo: Begin the project

## Basic commands list

### Generate a migration file
`sudo bin/cake bake migration CreateLinks title:string content:text created modified`

### Launch the migration: create table in database
`sudo bin/cake migrations migrate`

### Generate model, controller and template + tests
`sudo bin/cake bake all links`

### Launch tests
`vendor/bin/phpunit`

### Launch tests + code coverage
`vendor/bin/phpunit --coverage-html webroot/coverage`

### Revert to a commit and push it
`git reset --hard commit_id`

`git push -f origin branch_name`

### Push to a remote branch
`git push origin local_branch:remote_branch`

### Selenium service configuration
[selenium as service](http://pietervogelaar.nl/ubuntu-14-04-install-selenium-as-service-headless)
To prevent several windows:
```php
parent::shareSession(true);
```
