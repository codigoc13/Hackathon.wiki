**Bienvenid@**

Objetivo | Incentivar el turismo en la comuna 13
-- | --
Preguntas que te pueden servir inspirar tu solución | ¿Cómo puede un turista autogestionar su visita a la comuna 13 (reservar tour, visitar lugares, conocer la oferta gastronómica? ¿Cómo se podría llevar el control de las vistas que llegan al grafitour? ¿Cómo pueden los turistas compartir a otros turistas su experiencia en el grafitour?
Criterios generales |**1.** Deben contarnos en mínimo 3 minutos cuál será la estrategia de solución del equipo **2.** Deben mostrar al menos el funcionamiento de uno de los entregables listado en cada reto.
Criterios técnicos | **1.** Deben desplegar un frontend, accesible desde una url pública. **2.** Su versión responsive debe funcionar correctamente en distintos dispositivos (especialmente mobile). **3.** Se debe seleccionar y utilizar un manual de marca (pueden usar el manual de marca de código C13). **4.** Los formularios existentes deben contar con validaciones de campos
Recomendaciones | **1.** Ten todo tu entorno de desarrollo listo **2.** Ponte de acuerdo con tus compañeros en la idea a trabajar y trabajen juntos en la solución **3.** No limites tu creatividad! :stuck_out_tongue_winking_eye: :bulb:

## Entregables

1. Presentar al monitor de equipo, la planeación y estrategia de solución del reto, esto incluye: 
> * Mock-ups
> * Diagrama MER
> * Distribución de responsabilidades entre los participantes del equipo

2. Desarrollo funcional de al menos 2 de los requerimientos (Pantallas -front-, servicios/endpoints -back-)
3. Desarrollo final y funcional de la totalidad de los requerimientos, desplegados y accesibles desde una url pública.

## Lista de requerimientos

**Contexto:** En palabra de Jeiihco y el Perro, sus creadores e integrantes de la Casa Kolacho, el  GRAFFITOUR se trata de un recorrido histórico, estético y político realizado por artistas callejeros del movimiento Hip Hop de la comuna 13 de Medellín: “A través de graffitis, se dan a conocer las historias que mueven e inspiran la esperanza y la búsqueda de mejores condiciones de vida para la comunidad, también se cuentan las historias de inequidades y violencias históricas que aún son presente en la zona”.

**Servicios:** Tour guiado

**Reglas de negocio:**

* Las reservas se pueden hacer sin ser usuario registrado
* Los tour tiene: Ruta, nombre, guia, hora, fecha, punto de encuentro
* Un usuario puede reservar 1 o más cupos en un mismo tour
* Los Tour tienen aforo máximo y mínimo.

### Requerimientos Front

* Pantalla 1

> Formulario de creación de Tour

* Pantalla 2

> Visualización de TODOS los tours disponibles

* Pantalla 3

> Formulario de reserva de cupo(s) para un tour

* Pantalla 4
> Visualización de TODOS los Tours reservados

### Requerimientos Back

**EndPoints:**

* EndPoint tipo POST para crear un Tour (consumidor de servicios).
* EndPoint tipo GET para ver los Tours existentes en la BD.
* EndPoint tipo POST para crear una reserva de Tour
* EndPoint tipo GET para ver las reservas existentes en la BD.


**Modelos:**
El equipo deberá crear los modelos necesarios que den solución a nivel de BD para lo solicitado, ejemplo: Producto, Servicios, Usuario, Etc, (Use las asesorías disponibles con los mentores).
