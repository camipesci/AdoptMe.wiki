# Objetivo

* Se muestra todo el catalogo de mascotas que estan en adopcion con su Nombre, Edad y una breve descripcion. 
* Opcion de poder filtrar por las principales caracteristicas Tipo (Perro/Gato), Genero (Macho/Hembra), Edad (rangos Cachorro-Joven-Adulto) y tamaño (Chico/Mediano/Grande). 

# Casos de Uso

![image](https://github.com/user-attachments/assets/8b4416cb-ee4c-4446-bfc3-3166d677819f)

Como usuario, 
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

# Diagrama entidad-relacion

![image](https://github.com/user-attachments/assets/07dd38b2-b250-4319-9bd2-4dbfb40dcf6e)

