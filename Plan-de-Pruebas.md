### **Objetivo de las pruebas**
----------------------------------
1. Verificar que el concesionario pueda gestionar de manera eficiente los pedidos de los clientes.
2. Asegurar la correcta comunicación con la casa matriz para el seguimiento de las importaciones.
3. Validar la precisión de los datos de inventario y precios.
4. Comprobar que el sistema permite generar reportes detallados sobre las ventas y el estado de los pedidos.


### **Tipos de Pruebas**
-----------------------------------

- **Pruebas Funcionales**:
     1. Crear, modificar y cancelar pedidos.
     2. Verificar el cálculo correcto de los precios y los impuestos.
     3.Seguir el estado de un pedido desde su creación hasta la entrega.
     4. Generar reportes de ventas por periodo, por modelo, por cliente.
- **Pruebas de Integración**:
     1. Verificar la integración con el módulo de la casa matriz (intercambio de datos de pedidos y estado de las importaciones).
- **Pruebas de Usabilidad**:
     1. Evaluar la facilidad de uso de la interfaz para el concesionario.
- **Pruebas de Rendimiento**:
     1. Medir el tiempo de respuesta del sistema en diferentes escenarios (carga de pedidos, generación de reportes).

### **Alcance**
--------------------------------------
- Gestión de pedidos de clientes (creación, modificación, cancelación).
- Seguimiento del estado de las importaciones (pedido confirmado, Producto en fabricación, en tránsito, entregado).
- Actualización de inventario.
- Generación de reportes de ventas y stock.
- Comunicación con la casa matriz (envío y recepción de información).

### **Pruebas**
-----------------------------------------
### 1. 
| Nombre del Caso de Uso | CU01: Realizar una reserva |
|------------------------|---------------------------|
| **Descripción de la Prueba** | Verificar que el cliente pueda realizar una reserva de un vehículo disponible. |
| **Precondición** | El cliente debe estar registrado y haber iniciado sesión. |
| **Datos de Entrada** | Información del vehículo (modelo, marca, precio) y datos de la reserva (nombre, identificación). |
| **Paso a Paso** | 1. Iniciar sesión como cliente. <br> 2. Seleccionar un vehículo disponible. <br> 3. Ingresar los datos requeridos para la reserva. <br> 4. Confirmar la reserva. |
| **Resultado Esperado** | El sistema debe registrar la reserva correctamente, mostrar el número de reserva y la confirmación de la misma. |

### 2. 
| Nombre del Caso de Uso | CU02: Confirmar una reserva |
|------------------------|----------------------------|
| **Descripción de la Prueba** | Verificar que el concesionario pueda confirmar la reserva del vehículo y notificar al cliente. |
| **Precondición** | El concesionario debe haber recibido una reserva pendiente. |
| **Datos de Entrada** | Información de la reserva (número de reserva, cliente, vehículo). |
| **Paso a Paso** | 1. Iniciar sesión como concesionario. <br> 2. Consultar las reservas pendientes. <br> 3. Seleccionar una reserva. <br> 4. Confirmar la reserva. |
| **Resultado Esperado** | La reserva debe ser confirmada y el cliente notificado. |


### 3. 
| Nombre del Caso de Uso | CU03: Consultar el estado de una reserva |
|------------------------|-----------------------------------------|
| **Descripción de la Prueba** | Verificar que el cliente pueda consultar el estado de su reserva. |
| **Precondición** | El cliente debe tener una reserva activa. |
| **Datos de Entrada** | Número de reserva. |
| **Paso a Paso** | 1. Iniciar sesión como cliente. <br> 2. Navegar a la sección de "Mis Reservas". <br> 3. Ingresar el número de reserva. <br> 4. Consultar el estado de la reserva. |
| **Resultado Esperado** | El sistema debe mostrar el estado actual de la reserva. |

### 4. 

| Nombre del Caso de Uso | CU04: Iniciar proceso de importación de un vehículo |
|------------------------|---------------------------------------------------|
| **Descripción de la Prueba** | Verificar que el concesionario pueda iniciar el proceso de importación de un vehículo desde la casa matriz. |
| **Precondición** | Se debe haber realizado una reserva para el vehículo. |
| **Datos de Entrada** | Número de placa del vehículo, país de origen, fecha estimada de llegada. |
| **Paso a Paso** | 1. Iniciar sesión como concesionario. <br> 2. Seleccionar la reserva confirmada. <br> 3. Iniciar el proceso de importación. |
| **Resultado Esperado** | Se crea un registro de importación, se notifica al concesionario y a la casa matriz sobre el inicio del proceso, y se genera un número de seguimiento y la fecha estimada de llegada. |


### 5. 
| Nombre del Caso de Uso | CU05: Entregar vehículo al cliente |
|------------------------|-----------------------------------|
| **Descripción de la Prueba** | Verificar que el concesionario pueda realizar la entrega de un vehículo al cliente. |
| **Precondición** | La reserva debe estar en estado "listo para entrega" y el vehículo debe haber llegado al concesionario. |
| **Datos de Entrada** | Número de reserva, número de placa del vehículo. |
| **Paso a Paso** | 1. Iniciar sesión como concesionario. <br> 2. Consultar las reservas en estado "listo para entrega". <br> 3. Confirmar la entrega del vehículo al cliente. |
| **Resultado Esperado** | Se actualiza el estado de la reserva a "entregado" y se genera la documentación necesaria para la entrega. |

### 6. 

| **Nombre del Caso de Uso**        | CU05: Entregar vehículo al cliente (Fallo en la entrega) |
|-----------------------------------|----------------------------------------------------------|
| **Descripción de la Prueba**      | Verificar que el sistema no permita entregar un vehículo que no está en estado "listo para entrega". |
| **Precondición**                  | El vehículo no debe estar en estado "listo para entrega". |
| **Datos de Entrada**              | Número de reserva, número de placa del vehículo. |
| **Paso a Paso**                   | 1. Iniciar sesión como concesionario.<br>2. Consultar las reservas.<br>3. Intentar entregar un vehículo que no está listo para entrega. |
| **Resultado Esperado**            | El sistema muestra un mensaje de error indicando que el vehículo no puede ser entregado. |

### 7. 

| Nombre del Caso de Uso | CU06: Consultar pedidos realizados |
|------------------------|------------------------------------|
| **Descripción de la Prueba** | Verificar que la casa matriz pueda consultar los pedidos realizados por el concesionario, visualizando la cantidad de vehículos solicitados y sus características. |
| **Precondición** | El concesionario debe haber realizado pedidos previos. |
| **Datos de Entrada** | N/A |
| **Paso a Paso** | 1. Iniciar sesión como casa matriz. <br> 2. Navegar a la sección de pedidos. <br> 3. Consultar los pedidos realizados. |
| **Resultado Esperado** | El sistema muestra la cantidad de vehículos solicitados, las marcas, modelos, colores y demás características. |


### 8.
| Nombre del Caso de Uso | CU07: Registrar nuevo tipo de vehículo |
|------------------------|---------------------------------------|
| **Descripción de la Prueba** | Verificar que la casa matriz pueda registrar un nuevo tipo de vehículo ingresando los datos solicitados. |
| **Precondición** | N/A |
| **Datos de Entrada** | Marca, modelo, año de fabricación, color, precio, tipo de combustible, país de origen. |
| **Paso a Paso** | 1. Iniciar sesión como casa matriz. <br> 2. Acceder a la sección de registro de vehículos. <br> 3. Ingresar los datos del nuevo tipo de vehículo. |
| **Resultado Esperado** | El nuevo vehículo queda registrado en el sistema y disponible para los concesionarios. |

### 9. 

| **Nombre del Caso de Uso**        | CU07: Registrar nuevo tipo de vehículo (Vehículo duplicado) |
|-----------------------------------|------------------------------------------------------------|
| **Descripción de la Prueba**      | Verificar que el sistema no permita registrar un vehículo duplicado. |
| **Precondición**                  | El vehículo ya debe estar registrado en el sistema. |
| **Datos de Entrada**              | Marca, modelo, año de fabricación, color, precio, tipo de combustible, país de origen (datos ya existentes en el sistema). |
| **Paso a Paso**                   | 1. Iniciar sesión como casa matriz.<br>2. Intentar registrar un nuevo vehículo con los mismos datos de uno que ya existe.<br>3. Confirmar el intento de registro. |
| **Resultado Esperado**            | El sistema muestra un mensaje de error indicando que el vehículo ya está registrado. |

### 10.

| Nombre del Caso de Uso | CU08: Verificar disponibilidad de vehículos solicitados |
|------------------------|--------------------------------------------------------|
| **Descripción de la Prueba** | Verificar que la casa matriz pueda verificar si los vehículos solicitados por el concesionario están en stock o en proceso de fabricación. |
| **Precondición** | El concesionario debe haber solicitado vehículos. |
| **Datos de Entrada** | N/A |
| **Paso a Paso** | 1. Iniciar sesión como casa matriz. <br> 2. Acceder a los pedidos. <br> 3. Consultar el estado de los vehículos solicitados. |
| **Resultado Esperado** | El sistema muestra si los vehículos solicitados están en stock o en proceso de fabricación. |
 
### 11. 

| Nombre del Caso de Uso | CU09: Modificar información de vehículos |
|------------------------|------------------------------------------|
| **Descripción de la Prueba** | Verificar que la casa matriz pueda modificar las características, precios y disponibilidad de los vehículos en el catálogo. |
| **Precondición** | El vehículo debe estar registrado en el catálogo. |
| **Datos de Entrada** | Características, precios, disponibilidad del vehículo. |
| **Paso a Paso** | 1. Iniciar sesión como casa matriz. <br> 2. Acceder al de catálogo de vehículos. <br> 3. Modificar la información del vehículo. |
| **Resultado Esperado** | El sistema actualiza la información del vehículo y los concesionarios pueden ver la información actualizada. |

### 12. 
| Nombre del Caso de Uso | CU10: Calcular impuestos de importación |
|------------------------|----------------------------------------|
| **Descripción de la Prueba** | Verificar que la casa matriz pueda calcular los impuestos asociados a la importación de vehículos basándose en el tipo y valor del vehículo. |
| **Precondición** | El concesionario debe haber solicitado la importación de vehículos. |
| **Datos de Entrada** | Tipo de vehículo, valor del vehículo. |
| **Paso a Paso** | 1. Iniciar sesión como casa matriz. <br> 2. Acceder a la sección de importación. <br> 3. Calcular los impuestos basados en los datos del vehículo. |
| **Resultado Esperado** | El sistema genera un resumen del costo total, incluyendo impuestos y aranceles. |

### 13. 

| Nombre del Caso de Uso | CU11: Entregar vehículo solicitado |
|------------------------|-----------------------------------|
| **Descripción de la Prueba** | Verificar que la casa matriz pueda coordinar la entrega del vehículo solicitado al concesionario importador. |
| **Precondición** | El concesionario debe haber solicitado vehículos. |
| **Datos de Entrada** | Fecha de salida del vehículo. |
| **Paso a Paso** | 1. Iniciar sesión como casa matriz. <br> 2. Consultar las solicitudes de importación. <br> 3. Registrar la fecha de salida del vehículo y coordinar la entrega. |
| **Resultado Esperado** | El sistema actualiza el estado de la reserva y coordina la entrega del vehículo. |

