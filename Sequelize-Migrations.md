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