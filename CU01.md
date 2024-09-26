Campo | Información
-- | --
Autor | Sam
Nombre | Registrar usuario
Descripción | El usuario se registra en el sistema, proporcionando sus datos y seleccionando su rol (Cliente, Administrador del Concesionario, Fabricante).
Datos de entrada | Nombre, nombre de usuario, contraseña, confirmación de contraseña, Teléfono, rol (Cliente, Administrador del Concesionario, Fabricante).
Datos de salida | Confirmación de registro
Actor | Usuario (Cliente, Administrador, Fabricante)
Requerimiento base | RQ-1
Precondiciones | El usuario no debe estar registrado previamente.
Postcondiciones | El usuario queda registrado en el sistema con el rol seleccionado
Mockup | N/A

## **Flujo**
-----------------------
Actor | Sistema
-- | --
El usuario accede a la página de registro |  
Elige su rol (Cliente, Administrador del Concesionario, Fabricante) |  
Ingresa sus datos (nombre, Nombre de usuario ,contraseña, Teléfono) |  
Confirma los datos | 
  | Registra la información
Recibe la confirmación del registro | 

## **Excepciones**
-------------------------
Paso | Solución
-- | --
La contraseña no coincide  | Notificar al usuario y redirigir para que escriba la contraseña nuevamente
El usuario ya esta registrado| Notificar al usuario y solicitar que use otro nombre de usuario o que inicie sesion.
