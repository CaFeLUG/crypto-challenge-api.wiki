# CCC API

Documentación de la API.

## Recursos no autenticados

Method | Resource | Request | Response | Description
------ | ------ | ------- | -------- | -----------
GET | /users/ | - | `["<username>"]` | List of Users (among all Contests).
GET | /users/[username] | - | `{"score":"...","challenges":["<challenge id>"]}` | Current total score and list of solved Challenges IDs for the User (among all Contests).
POST | /users/[username] | `{"password":"..."}` | `{"jwt":"..."}` | Creates a new user (if it wasn't registered) and logs the user in, returning a valid session JWT. If the user was already registered, the password must match or an auth error is returned.
GET | /users/[username]/contests/ | - | `["<contest id>"]` | List of Contests the user has participated/is participating.
GET | /users/[username]/contests/[contest id] | - | `{"score":"...","challenges":["..."]}` | Score and solved Challenges for the User in the selected Contest. `contest id` can be *current* for the current contest, if any.
GET | /users/[username]/challenges/ | - | `["<challenge id>"]` | List of Challenges the user has solved.

Method | Resource | Request | Response | Description
------ | ------ | ------- | -------- | -----------
GET | /challenges/ | - | `["<challenge id>"]` | List of Challenges IDs (among all Contests).
GET | /challenges/[challenge id] | - | `{"name":"...","score":"<points>","description":"...","hints":["..."]}` | Challenge name, score to earn if solved, description and list of hints (if any).
GET | /challenges/[challenge id]/users/ | - | `["<username>"]` | List of Users that solved the given Challenge (among all Contests).
GET | /challenges/[challenge id]/contests/ | - | `["<contest id>"]` | List of Contests where the given Challenge was solved (if any).

Method | Resource | Request | Response | Description
------ | ------ | ------- | -------- | -----------
GET | /contests/ | - | `["<contest id>"]` | List of all Contests IDs.
GET | /contests/[contest id] | - | `{"id":"<contest id>","name":"...","started":"<timestamp>","finished":"<timestamp>","lifespan":"<seconds>","rules":["..."]}` | Information about a contest. If the contest is ongoing, *finished* is empty. `contest id` can be *current* for the current contest, if any.
GET | /contests/[contest id]/users/ | - | `["<username>"]` | List of usernames participating in a particular Contest. `contest id` can be *current* for the current contest, if any.
GET | /contests/[contest id]/challenges/ | - | `["<challenge id>"]` | List of Challenges IDs for a particular Contest. `contest id` can be *current* for the current contest, if any.
GET | /contests/[contest id]/scores/ | - | `{"<username>":"<score>"}` | Collection of total scores per user for the given Contest. `contest id` can be *current* for the current contest, if any.

Method | Resource | Request | Response | Description
------ | ------ | ------- | -------- | -----------
GET | /errors/ | - | `["<error id>"]` | List of Error codes.
GET | /errors/[error id] | - | `{"type":"...","description":"..."}` | Details for a given Error code.

### Detalles

Un concurso (Contest) es un ciclo de desafíos (Challenges), que tiene una fecha de inicio, una duración determinada y un ID único. Puede obtenerse una lista de reglas si está definida.

Cada desafío de la colección de desafíos (Challenges) posee un ID, único entre todos los concursos. Nótese que no todos los desafíos pueden estar disponibles para el actual concurso, sino los listados en /contests/current/challenges.  Los puntos otorgados por cada desafío suman para el total del usuario, así como para el subtotal del concurso. Solo pueden resolverse los desafíos una vez.

El nombre de usuario puede ser cualquier identificador único (como dirección de email) mayor a 4 letras. La contraseña debe tener al menos 12 caracteres de longitud y estar compuesto por, al menos, letras minúsculas y números. Cuando un usuario inicia sesión o se registra durante un concurso, automáticamente estará participando del mismo. Pueden consultarse los usuarios participando del concurso actual mediante /contests/current/users

Al resolver correctamente un desafío (Challenge), se obtiene una prueba (proof) del hecho. La prueba es un string hexadecimal de 32 caracteres que se forma con una llave del sistema, el nombre del usuario y el ID del desafío. Pseudocódigo: `proof = hmac_blake2b(data='USERNAME + CHALLENGE_ID', key='SYSTEM_PROOF_KEY', size='32')`.

Siempre que una consulta de error, devolverá un objeto del tipo `{"error":"<error id>"}`, con el que puede consultarse a /errors/[error id] para tener más información.

## Tabla de recursos autenticados

User must be logged in. Valid session JWT must be in the request header as `Authorization: JWT <token>`.

Method | Resource | Request | Response | Description
------ | ------ | ------- | -------- | -----------
POST | /challenges/[challenge id] | `{"solution":"..."}` | `{"proof":"..."}` | Sends the solution for the selected challenge. If it is correct, a proof-of-solved hash is returned (can be used as proof that the solution was obtained). If it's not correct, an error is returned.

## Ejemplos

Un usuario desea ver la tabla de puntajes para el actual concurso y cuánto tiempo falta para que termine el mismo. Luego, se registra y envía una solución.

1. Tabla de puntajes  

    Obtener puntajes: `$scores = GET /contests/current/scores`.  

2. Determinar cuánto tiempo falta para el fin del concurso

    Obtener datos del concurso: `$contest = GET /contests/current`.
    Calcular tiempo restante: `$timeleft = ($contest['started'] + $contest['lifespan']) - time()`.

3. Registrar usuario

    Enviar contraseña: `POST /users/nuevousuario {'password':'secret'}`.

4. Enviar solución

    Solución para en desafío ID ac5569 (ejemplo) `POST /challenges/ac5569 {'solution':'rot13'}`.

----

Un usuario consulta su tabla de puntos para el concurso actual.

1. Tabla de puntos

    Obtener tabla para el usuario: `$user = GET /users/usuario/contests/current`.

----

Determinar qué desafíos quedan aún sin resolver para el concurso actual.

1. Concurso actual

    Obtener ID del concurso actual: `$contestId = GET /contests/current['id']`.

2. Desafíos

    Obtener desafíos para el concurso actual: `$challenges = GET /contests/current/challenges`.

3. Desafíos no resueltos

    Obtener desafíos resueltos para el concurso actual: `for $challenge in $challenges: do $unsolved[] = $challenge if ($contestId not in GET /challenges/$challenge/contests)`.