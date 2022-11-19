**Bienvenid@**

Objetivo | Automatizar los pagos y PQRS del servicio de parabólica e internet local
-- | --
Preguntas que te pueden servir inspirar tu solución | ¿Cómo podemos ayudar a mejorar la gestión de cobros del servicio de antena parabólica e internet de la comuna 13? ¿Cómo podemos hacer más ágil la gestión de PQRS del servicio?
Criterios generales |**1.** Deben **contarnos** en mínimo 3 minutos cuál será la estrategia de solución del equipo **2.** Deben mostrar al menos el funcionamiento de uno de los entregables listado en cada reto.
Criterios técnicos | **1.** Deben desplegar un frontend, accesible desde una url pública. **2.** Su versión responsive debe funcionar correctamente en distintos dispositivos (especialmente mobile). **3.** Se debe seleccionar y utilizar un manual de marca (pueden usar el manual de marca de código C13). **4.** Los formularios existentes deben contar con validaciones de campos
Recomendaciones | **1.** Ten todo tu entorno de desarrollo listo **2.** Ponte de acuerdo con tus compañeros en la idea a trabajar y trabajen juntos en la solución **3.** No limites tu creatividad! :stuck_out_tongue_winking_eye: :bulb:


## Entregables
1. Presentar al monitor de equipo, la planeación y estrategia de solución del reto, esto incluye (75 minutos): 
> * Seleccionar reto
> * Mock-ups
> * Diagrama MER
> * Distribución de responsabilidades entre los participantes del equipo

2. Desarrollo funcional de al menos 2 de los requerimientos (Pantallas -front-, servicios/endpoints -back-)

3. Desarrollo final y funcional de la totalidad de los requerimientos, desplegados y accesibles desde una url publica.

## Lista de requerimientos

**Contexto:** Compañía con 30 años de trayectoria en la comuna 13, ofrece los servicios de internet y parabólica a 18 de los 32 sectores de la comuna. Actualmente tiene serias dificultades para sistematizar y automatizar su proceso de registro de usuarios, servicios y finalmente poder facturar, a continuación te compartimos el detalle de los servicios que ofrecen a la comunidad.

**Productos:** Internet 20Megas, Internet 40Megas, Internet 60Megas, Internet 100Megas, televisión comunitaria estándar.

**Servicios:** Solo Internet XXMegas, Solo parabólica, combos (internet XXMegas + televisión comunitaria estándar)

**Reglas de negocio:** 
Un cliente puede tener uno o más servicios (Contratos) asociados a su número de cédula y en diferentes domicilios.
Los ciclos de facturación son independientes para cada cliente, se realiza mes vencido, contando desde el día que se  hace la instalación.
El servicio tiene: Referente de pago, fecha de corte, fecha de pago sin mora y fecha de pago con mora, mismas que permiten al cliente efectuar el proceso de pago en periodos determinados.

### Requerimientos Front

* Pantalla 1

> Formulario de creación de cliente (User Admin).

* Pantalla 2

> Visualización de usuarios existentes en BD (User Admin).

* Pantalla 3

> Formulario para crear un servicio asociado a un cliente (User Admin)

* Pantalla 4

> Visualización de servicios existentes en BD (User Admin).

### Requerimientos Back

**EndPoints:**

* EndPoint tipo POST para crear un usuario (consumidor de servicios).
* EndPoint tipo GET para ver los usuarios existentes en la BD.
* EndPoint tipo POST para crear servicios asociados a un usuario (Todo lo del producto se creará manualmente en la base de datos).
* EndPoint tipo GET para ver los servicios existentes en la BD.

**Modelos:**
El equipo deberá crear los modelos necesarios que den solución a nivel de BD para lo solicitado, ejemplo: Producto, Servicios, Usuario, Etc, (Use las asesorías disponibles con los mentores).

