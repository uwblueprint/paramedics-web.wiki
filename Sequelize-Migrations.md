**Original Documentation:** https://sequelize.org/master/manual/migrations.html

### Basic commands
*Make sure you are in the docker container first -* `./builder -e shell`

```
sequelize db:migrate - run all migrations that haven't been run yet
sequelize db:migrate:status - see list of all migrations and which ones have been run (`Up` vs `Down`)
sequelize db:migrate:undo - undo most recently run migration (runs `down` migration)
sequelize migration:generate --name [new_migration] - create a new migration file

sequelize db:seed:all - runs all seeders
sequelize db:seed:undo:all - runs all seeders
sequelize seed:generate --name [new_seeder] - create a new seeder file
```

### Notes
Each migration file should only contain a single schema change
* Sequelize does not properly support transactions within migrations - https://github.com/sequelize/sequelize/issues/7902
* Because of this, if we have multiple schema changes in a single migration and it fails midway, the executed changes are not rolled back but sequelize recognizes that the migration wasn't successfully run - when you try to run the same migration again, the previously executed changes will try to run again, which will most likely cause an error
* By breaking down our migrations with a single change in each, these changes can be rolled back if something goes wrong when running migrations