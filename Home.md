Welcome to the ghostylink wiki!

# HowTo: Begin the project

## Basic command lists

### Generate a migration file concerning a basic "Links" table
`sudo bin/cake bake migration CreateLinks title:string content:text created modified\

### Launch the migration: create table in database
`sudo bin/cake migrations migrate`

### Generate model, controller and template + tests for Links
`sudo bin/cake bake all links`

