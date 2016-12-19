Для работы валидации на стороне севера необходимо запустить скрипт в БД

db.runCommand( { collMod: "Contacts", validator: { $or: [ { Name: { $exists: true } }, { LName: { $exists: true } } ] }, validationLevel: "strict", validationAction:"error" } )