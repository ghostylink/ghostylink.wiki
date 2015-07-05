Some useful commands for the project contributors
#Generate code
Generating model, controller and template + tests structure
```bash
bin/cake bake all links
```
Build compressed and minimized css/javascript
```bash
./bin/cake asset_compress.asset_compress build
```
#Managing data base

Create a migration file called "migrationName"
```bash
./bin/cake bake migration migrationName field1:field1_type
```
Apply the created migrations
```bash
./bin/cake migrations migrate
```
#Git
Push to a remote branch
```bash
git push origin local_branch:remote_branch
```
#Tests
```bash
./vendor/bin/phpunit [--group Unit|Functional] [--filter MyTest]
                     [--coverage-html coverage]
```