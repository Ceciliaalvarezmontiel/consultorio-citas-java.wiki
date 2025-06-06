Desarrollé este sistema de administración de citas médicas como parte de la evidencia final para el curso de Computación en Java. Mi propósito fue diseñar una aplicación funcional, portable y sencilla que permitiera simular el funcionamiento básico de un consultorio clínico.

Objetivo del sistema

El objetivo principal del programa fue facilitar el registro y la gestión de doctores, pacientes y citas médicas. Además, decidí incluir un sistema de acceso mediante identificador y contraseña, con el fin de proteger los datos almacenados y asegurar que únicamente administradores autorizados puedan utilizar la aplicación.

Funcionalidades implementadas:

* Durante el desarrollo del sistema, implementé las siguientes funciones:
* Registrar doctores, incluyendo su identificador, nombre completo y especialidad.
* Registrar pacientes con su identificador y nombre completo.
* Crear citas médicas especificando la fecha, la hora y el motivo, y asociarlas tanto a un doctor como a un paciente.
* Validar el acceso al sistema mediante un usuario administrador.
* Guardar toda la información en archivos CSV dentro de una carpeta llamada db.
* Manejar errores de entrada o escritura para evitar fallos durante la ejecución.


Diagrama de Flujo



Diagrama de Clases



Clases del Proyecto:

Clase: DoctorDescripción: Representa a un médico del consultorio. Contiene su identificador único, nombre completo y especialidad.
Clase: PacienteDescripción: Representa a un paciente registrado en el sistema. Contiene identificador y nombre completo.
Clase: CitaDescripción: Representa una cita médica con fecha, hora y motivo. Está asociada a un doctor y un paciente.
Clase: AdministradorDescripción: Controla el acceso al sistema mediante un nombre de usuario y contraseña.
Clase: ArchivoManagerDescripción: Maneja la lectura y escritura de archivos CSV para guardar y recuperar la información de doctores y pacientes.
Clase: ControladorDescripción: Administra el flujo principal del programa. Muestra el menú, recibe entradas y llama a las funciones necesarias.
Clase: MainDescripción: Punto de entrada del programa. Crea una instancia del controlador y lo inicializa.
