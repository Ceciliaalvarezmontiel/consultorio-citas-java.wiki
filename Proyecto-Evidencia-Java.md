_Desarrollé este sistema de administración de citas médicas como parte de la evidencia final para el curso de Computación en Java. Mi intención fue construir una aplicación práctica y transportable, que lograra simular el funcionamiento esencial de un consultorio clínico._

**Objetivo del sistema:**

El propósito central del programa fue permitir el registro y la gestión de doctores, pacientes y citas médicas. También, integré un método de acceso por usuario y clave para proteger los datos y limitar el uso del sistema sólo a administradores con permisos.

**Funcionalidades incluidas:**
* Durante la construcción del programa, desarrollé las siguientes funciones:
* Alta de doctores con ID, nombre completo y su especialidad.
* Registro de pacientes usando su identificador y nombre.
* Creación de citas médicas asignando fecha, hora y motivo, enlazándolas con un doctor y un paciente.
* Verificación de acceso mediante un administrador registrado.
* Almacenamiento de toda la información en archivos CSV dentro de la carpeta db.
* Prevención y manejo de errores comunes al guardar o leer los archivos.

**Requerimientos técnicos y preparativos:**
* Utilicé JDK 11 para el desarrollo.
* Trabajé en el entorno Apache NetBeans.
* Se instaló Git para control de versiones.
* El repositorio fue administrado desde GitHub con los archivos README.md y .gitignore.
* La carpeta db está excluida por seguridad usando .gitignore.
* El código fue adaptado para poder compilarse en formato FAT JAR.

**Diagrama de Flujo**

<img width="372" alt="image" src="https://github.com/user-attachments/assets/a11fbcd6-be56-4e63-9dc7-3566d04284fe" />

**Diagrama de Clases**

<img width="327" alt="image" src="https://github.com/user-attachments/assets/5afc9c29-9c7d-4391-affd-831b9d21ac58" />

**Clases que construyen el sistema:**

- Doctor

Descripción: Representa un doctor con su ID, nombre completo y especialidad.

- Paciente

Descripción: Representa un paciente registrado. Incluye identificador único y nombre.

- Cita

Descripción: Representa una cita médica, con fecha, hora y motivo, y está ligada a un doctor y un paciente.

- Administrador

Descripción: Controla el acceso al sistema mediante usuario y contraseña.

- ArchivoManager

Descripción: Encargada de leer y escribir en archivos CSV para los registros de doctores y pacientes.

- Controlador

Descripción: Gestiona el menú, recibe datos del usuario y ejecuta las operaciones.

- Main

Descripción: Punto inicial del programa. Crea y lanza el controlador.

**Pseudocódigo:**

Mostrar "Bienvenida al sistema de administración de citas"
Repetir
    Mostrar "Menú principal"
    Mostrar "1. Dar de alta doctor"
    Mostrar "2. Dar de alta paciente"
    Mostrar "3. Crear cita médica"
    Mostrar "4. Salir"
    
    Leer opción del usuario
 
    Si opción = 1 Entonces
        Mostrar "Ingrese ID del doctor"
        Leer idDoctor
        Mostrar "Ingrese nombre del doctor"
        Leer nombreDoctor
        Mostrar "Ingrese especialidad del doctor"
        Leer especialidadDoctor
 
        Crear objeto Doctor con los datos ingresados
        Guardar objeto Doctor en archivo CSV
 
    Si opción = 2 Entonces
        Mostrar "Ingrese ID del paciente"
        Leer idPaciente
        Mostrar "Ingrese nombre del paciente"
        Leer nombrePaciente
 
        Crear objeto Paciente con los datos ingresados
        Guardar objeto Paciente en archivo CSV
 
    Si opción = 3 Entonces
        Mostrar lista de doctores desde archivo CSV
        Mostrar lista de pacientes desde archivo CSV
 
        Mostrar "Ingrese ID del doctor"
        Leer idDoctorSeleccionado
        Mostrar "Ingrese ID del paciente"
        Leer idPacienteSeleccionado
        Mostrar "Ingrese fecha de la cita (dd/mm/aaaa)"
        Leer fechaCita
        Mostrar "Ingrese hora de la cita (hh:mm)"
        Leer horaCita
        Mostrar "Ingrese motivo de la cita"
        Leer motivo
 
        Crear objeto Cita con los datos ingresados
        Guardar objeto Cita en archivo CSV
 
Hasta que opción = 4
 
Mostrar "Gracias por utilizar el sistema"
Fin del programa

