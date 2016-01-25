# Packages installation
## Required packages
| Package name  | Description | 
| ------------- |:-------------:| 
| `mysql` | Database server|
| `php` | Web programing language| 
|`php-intl`|Required to run CakePHP|
| `git` | source control manager|

## Optional packages
| Package name  | Description | 
| ------------- |:-------------:| 
| `apache`     | Web server | 
| `phpmyadmin` | Web interface to manage your mysql database| 
| `maildev` | A basic smtp server to catch mails sent in development mode|
| `docker` | Platform to build, ship, and run distributed applications |

# Configuring your git access
```bash
# Generate your ssh key and PUT a pass-phrase
ssh-keygen
ls ~/.ssh/
id_rsa  id_rsa.pub  known_hosts
# Configure your email address (here globally but can be per repository).
# (Put an email address known by GitHub)
git config --global user.email "my-super-email@host.org"
```
Put the value of the id_rsa.pub in your github account SSH Keys settings

```bash
git clone git@github.com:ghostylink/ghostylink.git && cd ghostylink
echo "This is a test from $(git config user.email)"  >> test-git.txt
git add test-git.txt
git commit -m "Test git connection"
git pull
git push
```
You should see in github your new commit with the corresponding user account

# Install project dependencies
First get composer at [https://getcomposer.org/download/](https://getcomposer.org/download/)
You should then be able to launch the following commands in your project directory
```bash
php composer.phar --version
php composer.phar update
```
# Configuring the MySQL database
## Create a mysql user and databases
* Create a local user `ghostylink`.

For simplicity the user could have all right on the following databases. <br/>
Be sure to put databases character encoding set to `utf8_general_ci`
* Create a development database `ghostylink`. 
* Create a tests database `ghostylink_test` 
* Create a tests template database `ghostylink_test_tempalte`

## Initialize databases schema
At this moment you should see something like:
```bash
./bin/cake migrations status

Welcome to CakePHP v3.1.8 Console
---------------------------------------------------------------
App : src
Path: /home/kremy/Developments/web/ghostylink/src/
PHP : 5.6.17
---------------------------------------------------------------
using migration path /home/kremy/Developments/web/ghostylink/config/Migrations
using environment default

 Status  Migration ID    Migration Name 
-----------------------------------------
   down  20150404212928  CreateLinks 
   down  20150418150254  AddTokenToLinks 
```
To initialize the **development** databases schema :
Check in the `config/boostrap.php`
```php
Configure::load('app', 'default');
//Configure::load('app_tests', 'default');
```
and run the following command
```bash
./bin/cake migrations migrate

Welcome to CakePHP v3.1.8 Console
---------------------------------------------------------------
App : src
Path: /home/kremy/Developments/web/ghostylink/src/
PHP : 5.6.17
---------------------------------------------------------------
using migration path /home/kremy/Developments/web/ghostylink/config/Migrations
using environment default
using adapter mysql
using database ghostylink

 == 20150404212928 CreateLinks: migrating
 == 20150404212928 CreateLinks: migrated 0.2401s

 == 20150418150254 AddTokenToLinks: migrating
 == 20150418150254 AddTokenToLinks: migrated 0.6753s
```

Initialize schema **for testing**

```php
//Configure::load('app', 'default');
Configure::load('app_tests', 'default');
```
and run the following command
```bash
./bin/cake migrations migrate -c test_schema
```
You can now back to the `app` configuration

# Checking configuration
Launch the development server
```bash
./bin/cake server &
```
Go to this address [http://localhost:8765/check-config](http://localhost:8765/check-config) everything should be green.
# Configuring your IDE
## Netbeans configuration (8.1)

### Usefull netbeans plugin
First you may want to install the following NetBeans plugins : `cakePHP, git`.<br/>
You can do it in the interface with `Tools -> Plugins`

### Clone repository
In `Team -> Git -> Clone` specify the following url : <br/>
`github.com:ghostylink/ghostylink.git`
use the authentication with ssh key

### Configuring coding style checker
Install the [phpcsmd plugin](http://plugins.netbeans.org/plugin/42434/phpcsmd). 
In `Tools -> Options -> PHP -> PHPCSMD` :
* Activate `update on save` and `check file on open` options
* Check the PHPCS checkbox
* Put <path-to-ghostylink>/vendor/bin/phpcs 
* Use the PSR2 standard

### Configuring test runner
#### Unit test
On the project properties in the test section / PHPUnit:
* Use a bootstrap file <ghostylink-dir>/tests/bootstrap.php
* Use a custom XML file <ghostylink-dir>/PHPUnitconfig.xml
* Use custom PHPUnit script <ghostylink-dir>/vendor/bin/phpunit 
 
On a test directory, `Right click -> run tests`

**Note** : You may have first the following error displayed:
```bash
PHP Fatal error:  Trait 'Aura\Framework\Test\WiringAssertionsTrait' not found ...
```
It is an issue using `./vedor/bin/phpunit . ` command. Rerun test with the icon will perform the desired tests.
 
#### Selenium tests
Download the latest version of selenium standalone jar [here](http://www.seleniumhq.org/download/). <br/>
On the service tab:
* Right click on the selenium item. 
* Put pass to your selenium jar.
* Start the service

On the project:
* Right click on `Run Selenium tests`.
* Configure selenium test location to `tests/TestCase/Selenium`

**Note**: To pass all the tests you will need the `maildev` tool to catch emails sending.






