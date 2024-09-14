# Objetivo

* Se muestra todo el catalogo de mascotas que estan en adopcion con su Nombre, Edad y una breve descripcion. 
* Opcion de poder filtrar por las principales caracteristicas Tipo (Perro/Gato), Genero (Macho/Hembra), Edad (rangos Cachorro-Joven-Adulto) y tamaño (Chico/Mediano/Grande). 

# Casos de Uso
## Busqueda de adopcion
![image](https://github.com/user-attachments/assets/8b4416cb-ee4c-4446-bfc3-3166d677819f)


Como usuario con ayuda de filtros voy a buscar una mascota para adoptar.

# Frontend

Los principales componentes son:

adoptions.component.ts  -> Contiene la logica para mostrar el perfil de la mascota que esta en adopcion    
adoptions-service.ts    -> Se encarga de interactuar para realizar peticiones a los distintos endpoints provistos por el backend. (Adopciones)

Componentes compartidos
shared.module.ts

filters.component.ts      -> Contiene la logica para mostrar los filtros 
side-bar.componet.ts      -> Menu de navegacion
header-user.component.ts  -> Contiene el logo de la aplicacion (Futuro contendra informacion del usuario)

# Backend
Los principales componentes del backend son el modelo Adopción, que contiene un usuario asociado (User) y una mascota (Pet). También tenemos un Dto asociado a cada entidad para mappear las respuestas. 
El modelado se persiste y recupera a traves de sus respectivos Dao. Contamos con un servicio de Adoption, que se encarga de hacer la query al Dao mappearlo y devolverlo al Controller (por ahora solo recupera datos persistido). Por último contamos con el AdoptionController, que se encarga de manejar las request, derivarlas al service y luego devolver la respuesta del service.
<p>Contamos con dos servicios:</p>
<p>@GET /adoption/{ownerId}</p>
<p>@GET /adoption/search?params</p>

<p>Resumen del flujo:</p>
<p>AdoptionController        -> Recibe las request y las procesa, devuelve un objeto con un mensaje de status y los datos correspondientes.
AdoptionService           -> Recupera los datos de la base de datos y los mappea a un Dto de respuesta para devolverlo.
AdoptionDao               -> Se encarga de la interacción con la base de datos </p>

# Diagrama entidad-relacion

![image](https://github.com/user-attachments/assets/07dd38b2-b250-4319-9bd2-4dbfb40dcf6e)

