
Campo | Información
-- | --
Autor | Sam
Nombre | Iniciar sesión
Descripción | El usuario inicia sesión en el sistema proporcionando su nombre de usuario y contraseña. Dependiendo de su rol, es redirigido a la interfaz correspondiente, Si el usuario no se encuentra se muestra un mensaje de error y se le pide que se registre.
Datos de entrada | nombre de usuario, contraseña.
Datos de salida | Acceso a la cuenta del usuario, redirección a la interfaz según el rol.
Actor | Usuario (Cliente, Administrador, Fabricante)
Requerimiento base |RQ-2
Precondiciones | 
Postcondiciones | El usuario es autenticado y redirigido a la interfaz adecuada.
Mockup | N/A


## **Flujo**
-----------------------

Actor | Sistema
-- | --
El usuario accede a la página de inicio de sesión |  
Ingresa su nombre de usuario y contraseña |  
Confirma los datos de inicio de sesión | Verifica el Usuario y la contraseña
  | Autentica al usuario
  | Redirige al usuario a su interfaz según su rol


## **Excepciones**
-----------------------
Paso | Solución
-- | --
El nombre de usuario o contraseña son incorrectos | Notificar al usuario del error y redirige para que los vuelva a ingresar
El usuario no se ha registrado| Notificar al usuario y muestra un mensaje que le pide que se registre


