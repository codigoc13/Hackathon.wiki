**Bienvenid@**

Objetivo | Crear una Calculadora de área utilizable para plantaciones en una terraza verde
-- | --
Preguntas que te pueden servir inspirar tu solución | ¿Cómo podemos ayudar a garantizar el aprovechamiento de cada metro cuadrado disponible en la terraza? ¿Cómo podemos maximizar la producción de las terrazas verdes por metro cuadrado?
Criterios generales |**1.** Deben contarnos en mínimo 3 minutos y máximo 10, cuál será la estrategia de solución del equipo **2.** Deben mostrar al menos el funcionamiento de uno de los entregables listado en cada reto.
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

**Contexto:** “Terrazas Verdes”, en su proyecto Piloto, vivirá en la Comuna 13 como una forma de mejorar la calidad de vida de sus habitantes, a través del cultivo de 5 toneladas de alimentos nutritivos en un año. Son Batá le apuesta a acciones que transformen realidades de la comunidad y contribuyan a la generación de oportunidades para sus habitantes. Este proyecto productivo, además de aliviar el hambre, se convierte en experiencia de crecimiento, cooperación y desarrollo para la comunidad, “vamos a aprovechar lo que esté a nuestro alcance, tenemos espacio, y esto nos permite generar vida, desarrollo. Veníamos del campo y ahora aquí, nos reencontramos con él, con nuestras raíces”, explica Carlos Sánchez, responsable de las Terrazas Verdes por parte de Son Batá.

**Servicios:** Instalación y puesta a punto de cultivos hidropónicos, producción de vegetales.

**Reglas de negocio:**

Para la instalación de una terraza verde se realiza una evaluación previa por parte de un experto en cultivos hidropónicos y un experto en seguridad y salud en el trabajo, para determinar variables como: Condiciones del cultivo, condiciones físicas del cuidador, condiciones de la infraestructura.

**Condiciones de cultivo:** Metros cuadrados de la terraza, exposición total al sol/día de la terraza, tipo de cultivo (Cama o pirámide).

**Condiciones físicas del cuidador:** Edad, Limitaciones físicas, Peso, Masa corporal, diámetro cintura (Para calcular sistema de pasillos de la terraza)

**Condiciones de infraestructura:** Acceso, enmallado, pasillos, cantidad de camas o pirámides.

Para mayor detalle revisar: [ContextoTerrazasVerdes](https://docs.google.com/document/d/10A_QmRN6stvnRTFWs2DGrjc3maCG4cJYWEswEjE3aYM/edit?usp=sharing)

El usuario que requiere la estimación de montaje y cultivo tiene: nombre completo, número de documento, email y celular.

### Requerimientos Front

* Pantalla 1

> Formulario para ingreso de variables de condiciones de cultivo, cuidador, infraestructura.

* Pantalla 2

>Resultados del cálculo basado en las variables ingresadas por el usuario:
>Cantidad de pasillos, metros cuadrados ocupados por pasillos, metros cuadrados cultivables, cantidad de camas/pirámides instalables / cantidad de plántulas por terraza. (Estimación de montaje y cultivo)

* Pantalla 3

> Formulario de creación de usuario.

* Pantalla 4

> Visualización de todos los usuarios con la última estimación realizada a su número de documento.

### Requerimientos Back

**EndPoints:**

* EndPoint tipo POST para crear un usuario (persona que requiere estimación de montaje y cultivo). Este servicio debe guardar el valor de la estimación.
* EndPoint tipo GET para ver los usuarios existentes en la BD.

**Modelos:**
El equipo deberá crear los modelos necesarios que den solución a nivel de BD para lo solicitado, ejemplo: Producto, Servicios, Usuario, Etc, (Use las asesorías disponibles con los mentores).
