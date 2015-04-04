Welcome to the ghostylink wiki!

# HowTo: Begin the project

## Basic commands list

### Generate a migration file
`sudo bin/cake bake migration CreateLinks title:string content:text created modified`

### Launch the migration: create table in database
`sudo bin/cake migrations migrate`

### Generate model, controller and template + tests for Links
`sudo bin/cake bake all links`

