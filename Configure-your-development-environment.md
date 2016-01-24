# Packages installation
## Required packages
| Package name  | Description | 
| ------------- |:-------------:| 
| `apache`     | Web server | 
| `mysql` | Database server| 
| `php` | Web programing language| 
| `git` | source control manager|

## Optional packages
| Package name  | Description | 
| ------------- |:-------------:| 
| `phpmyadmin` | Web interface to manage your mysql database| 
| `maildev` | A basic smtp server to catch mails sent in development mode|

# Configuring your git access
```bash
# Generate your ssh key and PUT a passphrase
ssh-keygen
ls ~/.ssh/
id_rsa  id_rsa.pub  known_hosts
# Configure your email address (here globally put you can also define one per repository).<br/>
# Put the email adress used to register in Github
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

# Configuring your IDE
## Netbeans configuration (8.1)
First you may want to install the following NetBeans plugins : `cakePHP, git`.<br/>
You can do it in the interface with `Tools -> Plugins`




