<img width="425" alt="image" src="https://github.com/al03056564-tecmilenio/cj-evidencia/assets/134810893/2d148b12-5e99-44fc-8856-1c687d420ed1">

### Clases
#### SistemaCitas
  > clase encargada del flujo y control principal de la aplicacion, se encarga de los inputs y de mostrar el menu
#### DataAccess
  > clase encargada de el acceso a los datos, tambien se encarga de cargar y guardar los datos a archivo
#### BaseEntity
  > clase padre para las clases que son entidades con una propiedad identificador
#### Doctor
  > clase referente a la entidad doctor, extiende BaseEntity
#### Paciente
  > clase referente a la entidad paciente, extiende BaseEntity
#### Cita
  > clase que representa citas, incluye referencias a doctor y paciente
#### Colores
  > clase que contiene constantes para los caracteres que representan colores de texto para el shell
#### MD5
  > clase para darle seguridad a el almacenamiento de las contrasenas de usuarios.