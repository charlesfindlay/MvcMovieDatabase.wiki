The seed creates initial values in db
you don't want duplicate entries in the database so the addorupdate updates existing records with seed values or adds a new record for non-existent records. Records would already exist if you're using a production database.
add-migration and update-database are used commands