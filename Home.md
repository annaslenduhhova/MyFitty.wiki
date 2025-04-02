# Manual de Usuario – MyFitty

## Índice
- [Introducción](#introducción)
- [Características](#características)
- [Instalación-y-configuración](#instalación-y-configuración)
- [Descripción-de-la-interfaz-de-usuario](#descripción-de-la-interfaz-de-usuario)
  - [Pantalla-Inicial-(Antes-del-Login)](#pantalla-inicial-antes-del-login)
  - [Pantalla-Principal-(Después-del-Login)](#pantalla-principal-después-del-login)
- [Uso-de-la-aplicación](#uso-de-la-aplicación)
  - [Registro-de-Usuario](#registro-de-usuario)
  - [Inicio-de-Sesión](#inicio-de-sesión)
  - [Gestión-de-Entrenamientos](#gestión-de-entrenamientos)
  - [Gestión-de-Ejercicios](#gestión-de-ejercicios)
  - [Creación-de-un-Nuevo-Ejercicio](#creación-de-un-nuevo-ejercicio)
  - [Ayuda-y-Soporte](#ayuda-y-soporte)
- [Detalles-Técnicos](#detalles-técnicos)
- [Solución-de-Problemas](#solución-de-problemas)
- [Créditos](#créditos)

## Introducción
MyFitty es una aplicación en Java diseñada para gestionar entrenamientos y ejercicios. Permite a los instructores:
- Registrar y autenticar usuarios.
- Programar entrenamientos para usuarios.
- Crear y modificar ejercicios.

## Características
- **Registro de Usuario:** Permite crear nuevos usuarios (instructores o clientes) mediante un formulario de registro.
- **Inicio de Sesión:** Los usuarios se autentican usando su correo y contraseña.
- **Gestión de Entrenamientos:** Programación de entrenamientos con selección de fecha, usuario, ejercicios y comentarios.
- **Modificación y Creación de Ejercicios:** Modificación de nombre, descripción y foto de los ejercicios; creación de nuevos ejercicios.
- **Soporte y Ayuda:** Diálogo de ayuda con información de recursos y créditos.
- **Mensajes y Notificaciones:** Diálogo de suscripción para ofertas exclusivas.

## Instalación y Configuración
1. **Requisitos Previos:**
   - Tener instalado el JDK.
   - Configurar una base de datos (se usa un archivo de propiedades `application.properties` para la conexión).
- Asegurarse de que el archivo `application.properties` tenga la URL de conexión correcta.
2. **Dependencias Necesarias:**
   - **[jTattoo](http://www.jtattoo.net):** Para el look and feel (por ejemplo, `com.jtattoo.plaf.graphite.GraphiteLookAndFeel`).
   - **[BCrypt](https://mvnrepository.com/search?q=bcrypt):** Biblioteca para encriptación de contraseñas (`at.favre.lib.crypto.bcrypt.BCrypt`).
   - **[MigLayout](https://www.miglayout.com):** Gestor de diseño para Swing (`net.miginfocom.swing.MigLayout`).
   - **Anna Calendar:** Para la selección de fechas en los entrenamientos (usa las clases `com.anna.calendar.MyCalendar` y `com.anna.calendar.DayClickedListener`). 
   - **JDBC Driver:** Según el motor de base de datos utilizado. Consulta la [documentación oficial de MySQL](https://www.mysql.com/get/Downloads/Connector-J/) o la [documentación del SQL Server JDBC Driver](https://docs.microsoft.com/en-us/sql/connect/jdbc/microsoft-jdbc-driver-for-sql-server).

3. **Configuración de Recursos:**
   - Coloca los recursos gráficos (por ejemplo, `icono.png`, `Calendar.png`, `runners.png`, `MenuIcon.png`) en la carpeta `/images/` del proyecto.

4. **Compilación y Ejecución:**
   - Compila el código fuente usando un IDE (NetBeans, Eclipse, etc.) o mediante línea de comandos.
- Ejecuta la aplicación iniciando la clase `Main`.

## Descripción de la Interfaz de Usuario

### Pantalla Inicial (Antes del Login)
- **MainBeforeLogin:**  
  Muestra el logo, un enlace web a www.fitty.com, y botones para iniciar sesión o registrarse.

![image](https://github.com/user-attachments/assets/f15ef9c9-278c-4517-a680-688cb3d5bb9e)

- Cuando pulsas el botón LOGIN, aparece un diálogo personalizado que invita a suscribirse a ofertas exclusivas.

![image](https://github.com/user-attachments/assets/4ad494b1-3812-4bff-8625-de86f4a5c6f8)

- Debes hacer login con tu e-mail y contraseña.
- En el mismo diálogo de login, hay un recurso para, si has olvidado la contraseña, ponerte en contacto a una dirección de e-mail para restablecerla.

![image](https://github.com/user-attachments/assets/d98db38f-dce1-46f2-a18d-f8a5336fac0a)

- **Register User:** Formulario de registro, donde puedes registrarte por el nombre, e-mail, poner una contraseña e indicar si eres instructor o no.

![image](https://github.com/user-attachments/assets/dd8f9f9c-4c76-46be-94ea-fc126ec5fb56)


### Pantalla Principal (Después del Login)
- **MainAfterLogin:**  
  Una vez autenticado, el instructor accede a la interfaz principal donde se muestra:
  - Un saludo personalizado con su nombre.
  - Listas de usuarios y entrenamientos.
  - Botones para crear un nuevo entrenamiento, crear un ejercicio y gestionar ejercicios existentes.

![image](https://github.com/user-attachments/assets/51cc73cb-5294-413f-a078-9c8ad2ffcc59)


## Uso de la Aplicación

### Registro de Usuario
1. Pulsa en **RegisterUser**.
2. Completa los campos: nombre, correo electrónico, contraseña y selecciona si es instructor.
3. Haz clic en **Register** para crear el nuevo usuario.


### Inicio de Sesión
1. Pulsa en **Login**.
2. Introduce tu e-mail y contraseña y pulsa **ENTER**.

### Gestión de Entrenamientos
1. Desde la interfaz principal, selecciona **New workout**.
2. En el panel de la derecha:
   - Escoge la fecha pulsando el icono del calendario.
   - Selecciona el usuario para quien se programa el entrenamiento.
   - Elige uno o más ejercicios (mantén presionada la tecla Ctrl para seleccionar múltiples opciones).
   - Añade comentarios adicionales si es necesario.
3. Pulsa **Create** para programar el entrenamiento.


https://github.com/user-attachments/assets/f57c8370-7f57-4f55-b9ed-cb1ec9eb1806


### Gestión de Ejercicios
1. En la pantalla principal, haz clic en **Manage exercise**.
2. Utiliza el panel de la derecha para:
   - Modificar el nombre, descripción o foto del ejercicio seleccionado.
   - Eliminar ejercicios (siempre que no estén asociados a un entrenamiento).



https://github.com/user-attachments/assets/8dcc950f-cd85-4b84-881e-2b39fd0a9160


### Creación de un Nuevo Ejercicio
1. En la pantalla principal, haz clic en **New exercise**.
2. Introduce los datos del nuevo ejercicio: nombre, descripción y selecciona una foto de vista previa.
3. Haz clic en **Create** para añadir el ejercicio al sistema.



https://github.com/user-attachments/assets/b6aece9a-f4ea-4454-b313-e2f2ece47312


### Ayuda y Soporte
- Haz clic en **Help** en el menú superior,  para ver créditos, recursos gráficos y enlaces a las licencias de uso.

## Detalles Técnicos
- **Acceso a Datos:**  
  La clase `DataAccess` se encarga de gestionar la conexión a la base de datos y ejecutar las operaciones CRUD. se encarga de:
  - Obtener usuarios (métodos para obtener los usuarios).
  - Gestionar entrenamientos (métodos para insertar y recuperar entrenamientos).
  - Administrar ejercicios (creación, modificación y eliminación de ejercicios).

- **Clases DTO (Data Transfer Objects):**
  - **Usuari.java:** Define los atributos del usuario, incluyendo nombre, correo, contraseña, foto, si es instructor y qué instructor tiene asignado.
  - **Workout.java:** Define los atributos sobre los entrenamientos tales como id, fecha, usuario asignado y comentarios.
  - **Exercici.java:** Define los atributos de los ejercicios, incluyendo id,  nombre, descripción y una imagen de demostración.

## Solución de Problemas
- **Problemas de Conexión a la Base de Datos:**  
  Verifica que el archivo `application.properties` esté correctamente configurado y que la base de datos esté en funcionamiento.

- **Errores en la Interfaz de Usuario:**  
  Asegúrate de que todas las librerías y recursos gráficos estén correctamente incluidos en el proyecto.

- **Problemas de Autenticación:**  
  Revisa que los datos de inicio de sesión sean correctos y que la encriptación de contraseñas (usando BCrypt) funcione correctamente.

### FAQ's (Preguntas Frecuentes)

**P: ¿Cómo puedo actualizar la configuración de la base de datos?**  
**R:**  
Modifica el archivo `application.properties` con la nueva URL de conexión, credenciales y otros parámetros necesarios. Luego, reinicia la aplicación para que los cambios surtan efecto.

**P: ¿Qué hago si la aplicación no carga los recursos gráficos?**  
**R:**  
Verifica que los archivos de imagen se encuentren en la carpeta `/images/` y que las rutas en el código sean correctas. También revisa la consola para detectar posibles errores durante la carga de recursos.

**P: ¿Cómo soluciono problemas de autenticación?**  
**R:**  
Asegúrate de que las credenciales ingresadas sean correctas y revisa que las contraseñas estén siendo encriptadas y almacenadas correctamente usando BCrypt. Comprueba también que el método de verificación coincida con el algoritmo de encriptación utilizado.

**P: ¿Por qué mi interfaz se ve mal en diferentes resoluciones?**  
**R:**  
Esto puede deberse al uso de posicionamiento absoluto (null layout). Se recomienda utilizar gestores de diseño (como BorderLayout o GridBagLayout) para que la interfaz se adapte de forma flexible a distintos tamaños de pantalla.

**P: ¿Dónde puedo encontrar más información sobre las dependencias utilizadas?**  
**R:**  
Puedes consultar los siguientes enlaces:
- [jTattoo](http://www.jtattoo.net)
- [BCrypt](https://github.com/patrickfav/bcrypt)
- [MigLayout](https://www.miglayout.com)
- [JDBC Driver de MySQL](https://www.mysql.com/get/Downloads/Connector-J/) o [JDBC Driver para SQL Server](https://docs.microsoft.com/en-us/sql/connect/jdbc/microsoft-jdbc-driver-for-sql-server).

## Créditos
- **Desarrollador:** Anna Slenduhhova
- **Curso:** DAM_DI
