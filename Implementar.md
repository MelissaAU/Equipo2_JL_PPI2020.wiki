# Modelo Entidad-Relación
![Modelo E-R](https://user-images.githubusercontent.com/66490208/97738929-0e820b00-1aad-11eb-8e1d-e8c8b599b3ee.jpeg)
# Modelo Relacional
![Modelo Relacional](https://user-images.githubusercontent.com/66490208/97742496-5b1c1500-1ab2-11eb-9654-4315d5d83899.jpeg)
# Inventario servicios del Backend
|Nombre: Iniciar sesión |
|-------|
|Objetivo: El Usuario ingresa usuario y contraseña para poder autenticarse y acceder <br> a las funcionalidades de la aplicación|

|Método |Url |Parámetros |Datos |
|-------|-------|-------|-------|
|POST|/Iniciosesion|{<br> "Correo": string, <br> "Contraseña":string <br> }|{ <br> "Autenticación":boolean, <br> "Cargo":string <br> }|

|Nombre: Registrarse |
|-------|
|Objetivo: El Usuario ingresará sus datos para existir en la base de datos|

|Método |Url |Parámetros |Datos |
|-------|-------|-------|-------|
|GET|/Registrarse|{<br> "Correo": String, <br> "Contraseña":string, <br> "Codigo_tipo_identificación": String, <br> "Documento": String, <br> "Tipo_Usuario": String, <br>}|{ <br> "Registro":Boolean, <br> "Cargo":string <br> }|


|Nombre: Agendar Cita |
|-------|
|Objetivo: El Usuario dará en obtener servicio y procederá a agendar una cita|

|Método |Url |Parámetros |Datos |
|-------|-------|-------|-------|
|POST|/Agendarcita|{ <br> "Tipo_Identificación": String, <br> "Documento_Cliente":String, <br> "Codigo_servicio": String, <br> "Fecha": Date, <br> "Documento_Vendedor": String, <br> "Codigo_tipo_Usuario": String, <br> "Tipo_identificación_Vendedor": String <br> }|{ <br> "Confirmación:": Boolean <br> }|

|Nombre: Actualizando servicio |
|-------|
|Objetivo: El vendedor actualizará su servicio ya sea en cuanto a valor o a días de disponibilidad|

|Método |Url |Parámetros |Datos |
|-------|-------|-------|-------|
|PUT|/ActualizarServicio|{<br> "Codigo_Servicio": String, <br> "Precio_Servicio": Int, <br> "Descripcción_Servicio": String <br> }|{ <br>  "Actualizado": Boolean <br> }|

|Nombre: Calificando servicio |
|-------|
|Objetivo: El Usuario que ha obtenido un servicio previamente, procederá a calificar el servicio en su perfil|

|Método |Url |Parámetros |Datos |
|-------|-------|-------|-------|
|POST|/Calificación|{<br> "Calificacion_Servicio": Int, <br> "Calificación_Vendedor":Int, <br> "Calificación_Cliente":Int <br> }|{ <br> "Calificado": String <br> }|

# Video de Navegabilidad y explicación del proyecto
https://www.youtube.com/watch?v=901N48M6YTg&feature=youtu.be