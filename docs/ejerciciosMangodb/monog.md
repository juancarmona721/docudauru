# EJERCICIOS CLASE MONGO DB

### Listar todos los documentos de la colección users.

db.users.find()


### Mostrar únicamente los campos first_name, last_name y email.


db.users.find({},{first_name:1,last_name:1,email:1})



### Obtener todos los usuarios cuyo role sea "admin".


db.users.find({role:{$eq:"admin"}})


### Buscar los usuarios cuyo country sea "Colombia".

db.users.find({country:{$eq:"Colombia"}})

### Listar los usuarios que estén activos (is_active = true).

db.users.find({is_active:{$eq:1}})

### Buscar los usuarios que no estén verificados (is_verified = false).



### Obtener los usuarios cuyo gender sea "Masculino".

### Listar los usuarios que vivan en la ciudad "Medellín".

### Buscar los usuarios que tengan al menos un hijo (children_count > 0).

