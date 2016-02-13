# Current tests results
| Tests        | Results          | Details | Branch |
| ------------- |:-------------:|:-----:|:-----:|
| Unit      | [![Build Status](http://jenkins.ghostylink.org/job/ghostylink_unit/badge/icon)](http://jenkins.ghostylink.org/job/ghostylink_unit/) |[![Build Status](http://doc.ghostylink.org/jenkins-tests-result.php?project=ghostylink_unit)](http://jenkins.ghostylink.org/job/ghostylink_unit/)  [![Build Status](http://doc.ghostylink.org/jenkins-tests-coverage.php?project=ghostylink_unit)](http://jenkins.ghostylink.org/job/ghostylink_unit/) | develop |
| Functional     | [![Tests results](http://jenkins.ghostylink.org/view/ghostylink/job/ghostylink_functional/badge/icon)](http://jenkins.ghostylink.org/view/ghostylink/job/ghostylink_functional/)   |[![Tests results](http://doc.ghostylink.org/jenkins-tests-result.php?project=ghostylink_functional#43)](http://jenkins.ghostylink.org/job/ghostylink_functional/)  [![Brower](http://doc.ghostylink.org/jenkins-selenium-firefox.php)](http://jenkins.ghostylink.org/job/ghostylink_functional/) | develop |
| Quality     | [![Tests results](http://jenkins.ghostylink.org/view/ghostylink/job/ghostylink_quality/badge/icon)](http://jenkins.ghostylink.org/view/ghostylink/job/ghostylink_quality/)   |[![Tests results](http://doc.ghostylink.org/jenkins-tests-result.php?project=ghostylink_quality)](http://jenkins.ghostylink.org/job/ghostylink_quality/)  | develop |
| Deploy | [![Build Status](http://jenkins.ghostylink.org/job/ghostylink_deploy/badge/icon)](http://jenkins.ghostylink.org/job/ghostylink_deploy/)     | N/A | master |

You can see CI process details here: [jenkins.ghostylink.org](http://jenkins.ghostylink.org/view/ghostylink/)
# Tests description
![CI process](http://doc.ghostylink.org/ci-process.svg)
# Launch tests
In order to write database schema only one time, tests use a copy of a template database schema generated from the migrations.
To initialize this template:
* create a database named tests `ghostylink_test_template` (or other value you specified in the `app_tests.php` file for the `test_schema` datasource configuration).
* Launch the command : `./bin/cake migrations migrate --connection=test_schema`

## Unit tests
```bash
./vendor/bin/phpunit --group Unit [--filter <TestClassName>]
```
## Functional tests
Make sure you have a selenium instance running. Be sure to work on the good database in bootstrap.php
```php
// Load an environment local configuration file.
// You can use a file like app_local.php to provide local overrides to your
// shared configuration.
//Configure::load('app', 'default');
Configure::load('app_tests', 'default');
```
Then run the tests:
```bash
./vendor/bin/phpunit --group Functional [--filter <TestClassName>]
```
## Remote CI server configuration
As a CI server does not have, in general, a GUI installed, a X server has to be used.
First a web browser must be installed and create a profile for selenium tests
```bash
apt-get install firefox
firefox -CreateProfile selenium
```
The following command launches a virtual screen with the Xvfb tool:
```bash
Xvfb -extension RANDR :99 -ac -screen 0 1024x768x24 
```
Start a new console. The display port has to be set for the selenium server:
```bash
export DISPLAY=:99
```
Finally the selenium server can be run as a node: 
```bash
java -jar <selenium-jar-location>/selenium-server-standalone.jar 
          -role node -hub 
          http://jenkins.ghostylink.org:4444/grid/register 
          -firefoxProfileTemplate <profile_location>
```
You can also choose to set selenium as a service for more robustness. See the [Pieter Vogelaar tutorial](http://pietervogelaar.nl/ubuntu-14-04-install-selenium-as-service-headless) to do this.
## Jenkins configuration
In order to view static coverage files set the system propertyto
System.setProperty("hudson.model.DirectoryBrowserSupport.CSP", "")

# Writing tests

You can write tests for several reasons
* **Tests Driven Development**:

The ghostylink project has been focused on code quality and testing. TDD methodology should be applied for each new features.
* **Correct a bug**

Each time a bug is reported, a unit and eventually a functional test should be added before correcting the issue. Passing the test will mean the bug is corrected
* **Improving tests suite** :+1: 

If you have spare time, you can add new tests to the tests suite :). Try, as far as possible, to focus improvements on non-well covered methods and on project risks

See current state of the tests suite on [Test suite dashboard](http://jenkins.ghostylink.org/view/ghostylink/job/ghostylink_unit/cloverphp/dashboard.html)

## Writing unit tests
You can add unit tests to check models (Entity, Links, Behavior), controllers and views.
If you create a new test file, do not forget to add the @group Unit instruction to inform Jenkins
on the test type
```php
/**
 * App\Controller\LinksController Test Case
 * @group Unit 
 * @group Controller
 */
class LinksControllerTest extends IntegrationTestCase
{
    //your tests here
}
```
## Writing functional tests
Ghostylink functional tests use the [selenium](http://docs.seleniumhq.org/) technology. 
In order to make test maintenance easier, please use the [selenium IDE](http://docs.seleniumhq.org/projects/ide/) and the [php formatter](https://addons.mozilla.org/en-US/firefox/addon/selenium-ide-php-formatters/) add-on to write and export tests in the PHPUnit format. 
As for unit tests, do not forget to set to @group directive to Functional.
```php
/**
 * @group Functional
 * @group Link 
 */
class LinksTest extends FunctionalTest
{
    public function testView() {
        //Selenium IDE generated code here
    }
}
```