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
Nombre del Caso de Uso | CU01: Realizar una reserva
-- | --
Descripción de la Prueba | Verificar que el cliente pueda realizar una reserva de un vehículo disponible.
Precondición | El cliente debe estar registrado y haber iniciado sesión.
Datos de Entrada | Información del vehículo (modelo, marca, precio) y datos de la reserva (nombre, identificacion).
Paso a Paso | 1. Iniciar sesión como cliente.2. Seleccionar un vehículo disponible.3. Ingresar los datos requeridos para la reserva.4. Confirmar la reserva.
Resultado Esperado | El sistema debe registrar la reserva correctamente, mostrar el número de reserva y la confirmación de la misma.

### 2. 
Nombre del Caso de Uso | Cancelar una reserva
-- | --
Descripción de la Prueba | Validar que el cliente pueda cancelar una reserva existente.
Precondición | El cliente debe tener una reserva activa.
Datos de Entrada | Número de reserva.
Paso a Paso | 1. Iniciar sesión como cliente.2. Ir a la sección de reservas.3. Seleccionar la reserva pendiente o confirmada.4. Solicitar la cancelación.
Resultado Esperado | El sistema debe cancelar la reserva y mostrar una confirmación de la cancelación.

### 3. 

Nombre del Caso de Uso | Iniciar proceso de importación
-- | --
Descripción de la Prueba | Verificar que el concesionario pueda iniciar el proceso de importación de un vehículo reservado.
Precondición | El concesionario debe tener acceso al sistema con una reserva confirmada.
Datos de Entrada | Detalles del vehículo y datos de importación (país de origen, fecha estimada).
Paso a Paso | 1. Iniciar sesión como concesionario.2. Seleccionar una reserva confirmada.3. Ingresar el país de origen y la fecha estimada de llegada.4. Confirmar el inicio del proceso de importación.
Resultado Esperado | El sistema debe actualizar el estado de la reserva e iniciar el proceso de importación, notificando al cliente y al fabricante.


