# Proyecto

## Descripción del proyecto

El proyecto consiste en desarrollar un sistema de administración de citas para un consultorio clínico utilizando Java.

El sistema permite controlar el acceso mediante administradores, registrar doctores, registrar pacientes y crear citas relacionando cada cita con un doctor y un paciente.

La información se almacena en archivos CSV dentro de la carpeta `db`.

---

## Diagrama de flujo

El flujo general del sistema es el siguiente:

1. El programa inicia.
2. Se inicializan la carpeta `db` y los archivos CSV necesarios.
3. Se solicita el identificador del administrador.
4. Se verifica si el administrador existe.
5. Si no existe, se rechaza el acceso.
6. Si existe, se solicita la contraseña.
7. Se verifica la contraseña.
8. Si es incorrecta, se rechaza el acceso.
9. Si es correcta, se muestra el menú principal.
10. El usuario puede registrar un doctor, registrar un paciente o crear una cita.
11. El sistema valida la información antes de almacenarla.
12. La información se guarda en los archivos CSV correspondientes.
13. El usuario puede continuar utilizando el menú o seleccionar la opción de salir.

<img width="1312" height="1199" alt="file_00000000904081f598e68a9daecc7cf3" src="https://github.com/user-attachments/assets/9f1c235d-2004-46f8-9642-6d4c0cbcbd16" />

---

## Estructura del programa

El sistema está compuesto por las siguientes clases:

- `Main`
- `Administrador`
- `Doctor`
- `Paciente`
- `Cita`

No se utiliza herencia entre estas clases. La clase `Main` controla la ejecución del programa y utiliza las demás clases para realizar las diferentes operaciones.

---

# Clase Main

La clase `Main` contiene el método principal del programa y controla la interacción con el usuario mediante la consola.

#### `main()`

Es el método principal del programa. Inicializa el sistema, solicita las credenciales del administrador y controla el menú principal.

Desde este método se realizan las operaciones de:

- Inicio de sesión.
- Registro de doctores.
- Registro de pacientes.
- Creación de citas.
- Validación de información.
- Salida del programa.

#### `leerTextoNoVacio()`

Solicita un dato al usuario y verifica que no esté vacío.

Si el usuario introduce un campo vacío, se muestra un mensaje de error y se vuelve a solicitar la información.

---

# Clase Administrador

La clase `Administrador` representa a los usuarios que tienen acceso al sistema.

#### `Administrador()`

Constructor que recibe el identificador y la contraseña del administrador.

#### `guardar()`

Guarda los datos del administrador en el archivo:

`db/administradores.csv`

#### `inicializar()`

Verifica que exista la carpeta `db` y crea los archivos CSV necesarios cuando no existen.

También crea un administrador inicial cuando el archivo de administradores está vacío.

#### `buscarPorIdentificador()`

Busca un administrador en el archivo `administradores.csv` utilizando su identificador.

Si encuentra el administrador, devuelve un objeto `Administrador`.

---

# Clase Doctor

La clase `Doctor` representa a los médicos registrados en el sistema.

#### `Doctor()`

Constructor que recibe el identificador, nombre y especialidad del doctor.

#### `guardar()`

Guarda los datos del doctor en:

`db/doctores.csv`

#### `existeIdentificador()`

Comprueba si el identificador de un doctor ya existe en el archivo de doctores.

#### `buscarPorIdentificador()`

Busca un doctor utilizando su identificador y devuelve el objeto correspondiente cuando existe.

---

# Clase Paciente

La clase `Paciente` representa a los pacientes registrados en el sistema.

#### `Paciente()`

Constructor que recibe el identificador y nombre del paciente.

#### `guardar()`

Guarda los datos del paciente en:

`db/pacientes.csv`

#### `existeIdentificador()`

Comprueba si el identificador del paciente ya se encuentra registrado.

#### `buscarPorIdentificador()`

Busca un paciente mediante su identificador y devuelve el objeto correspondiente cuando existe.

---

# Clase Cita

La clase `Cita` representa las citas registradas en el sistema.

Una cita relaciona a un paciente con un doctor.

#### `Cita()`

Constructor que recibe el identificador, fecha y hora, motivo, doctor y paciente.

#### `guardar()`

Guarda la información de la cita en:

`db/citas.csv`

La cita almacena los identificadores del doctor y del paciente para establecer la relación entre ellos.

#### `existeIdentificador()`

Comprueba si el identificador de una cita ya existe en el archivo correspondiente.

