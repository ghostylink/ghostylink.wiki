# Packages installation
## Required packages
| Package name  | Description | 
| ------------- |:-------------:| 
| `apache`     | Web server | 
| `mysql` | Database server|
| `php` | Web programing language| 
|`php-intl`|Required to run CakePHP|
| `git` | source control manager|

## Optional packages
| Package name  | Description | 
| ------------- |:-------------:| 
| `phpmyadmin` | Web interface to manage your mysql database| 
| `maildev` | A basic smtp server to catch mails sent in development mode|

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
git clone git@github.com:ghostylink/ghostylink.git
echo "This is a test from $(git config user.email)"  >> test-git.txt
git add test-git.txt
git commit -m "Test git connection"
git pull
git push
```
You should see in github your new commit with the corresponding user account

# Install project dependencies
First get composer at [https://getcomposer.org/download/](https://getcomposer.org/download/)
You should then be able to launch the following commands in your in your project directory
```bash
php composer.phar --version
php composer.phar update
```
# Configuring the MySQL database
* Create a local user `ghostylink`.

For simplicity the user could have all right on the following databases. <br/>
Be sure to put databases character encoding set to `utf8_general_ci`
* Create a development database `ghostylink`. 
* Create a tests database `ghostylink_test` 
* Create a tests template database `ghostylink_test_tempalte`

Initialize databases schema:


# Configuring your IDE
## Netbeans configuration (8.1)
First you may want to install the following NetBeans plugins : `cakePHP, git`.<br/>
You can do it in the interface with `Tools -> Plugins`

### Clone repository
In `Team -> Git -> Clone` specify the following url : <br/>
`github.com:ghostylink/ghostylink.git`
use the authentication with ssh key






