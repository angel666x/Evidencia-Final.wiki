Clases y estructura
main
Clase principal del sistema.

Encargada de la autenticación, el menú y la ejecución general.

Métodos:
main(): flujo principal del programa.
validarUsuario(): valida credenciales.
menu(), operaciones(): gestionan el menú principal.
altaMedico(), altaPaciente(), crearCita(), listarCitas(), etc.: CRUD básico de cada entidad.

Medico
Representa a un doctor en el sistema.

Atributos:
String nombre
String especialidad
String idMedico

Paciente
Representa a un paciente.

Atributos:
String idPaciente
String nombre

Cita
Representa una cita médica agendada.

Atributos:
String idCita
String fechaHora
String motivo
Medico medico
Paciente paciente