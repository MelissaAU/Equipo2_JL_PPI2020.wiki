# Modelo Entidad-Relación
![Modelo E-R](https://user-images.githubusercontent.com/66490208/97738929-0e820b00-1aad-11eb-8e1d-e8c8b599b3ee.jpeg)
# Modelo Relacional
![Modelo Relacional](https://user-images.githubusercontent.com/66490208/97007470-13701900-1507-11eb-9e99-47838ef43b2d.jpeg)
# Inventario servicios del Backend
|Nombre: Iniciar sesión |
|-------|
|Objetivo: El Usuario ingresa usuario y contraseña para poder autenticarse y acceder <br> a las funcionalidades de la aplicación|

|Método |Url |Parámetros |Datos |
|-------|-------|-------|-------|
|POST|/Iniciosesion|{<br> "Correo": string, <br> "Contraseña":string <br> }|{ <br> "Autenticación":boolean, <br> "Cargo":string <br> }|

|Nombre: Obteniendo un servicio |
|-------|
|Objetivo: El Usuario dará en obtener servicio y procederá a agendar una cita|

|Método |Url |Parámetros |Datos |
|-------|-------|-------|-------|
|GET|/Agendarcita|{ <br> "Documento":int, <br> "Dirección": string, <br> "Nombre": string, <br> "Apellido":string, <br> "Clasedeservicio":string, <br> "ValorS":int <br> }|{ <br> "btnagendar": boolean, <br> "Datoscompletos": boolean, <br> "Nombrevendedor":string <br> }|

|Nombre: Actualizando servicio |
|-------|
|Objetivo: El vendedor actualizará su servicio ya sea en cuanto a valor o a días de disponibilidad|

|Método |Url |Parámetros |Datos |
|-------|-------|-------|-------|
|PUT|/Actualizar|{<br> "Clasedeservicio": string, <br> "Valor": int, <br> "Disponibilidad": string <br> }|{ <br> "btnactualizar":boolean, <br> "Documentovendedor": int <br> }|

|Nombre: Calificando servicio |
|-------|
|Objetivo: El Usuario que ha obtenido un servicio previamente, procederá a calificar el servicio en su perfil|

|Método |Url |Parámetros |Datos |
|-------|-------|-------|-------|
|POST|/Perfil-calificación|{<br> "Estrellas":int, <br> "Calidad":int, <br> "Comentario":string <br> }|{ <br> "btncalificar": boolean, <br> "DocumentoCliente": int <br> }|

# Video de Navegabilidad y explicación del proyecto
https://www.youtube.com/watch?v=901N48M6YTg&feature=youtu.be