# EcoTech Solutions

Aplicación de consola en Python para administrar usuarios y personal, con roles de administrador y gerente, además de departamentos, proyectos y registros de horas. La aplicación utiliza **MySQL** para persistencia, `bcrypt` para operaciones relacionadas con contraseñas y `pwinput` para la entrada de contraseñas en terminal.

## Preparación

1. Instala Python y un servidor MySQL local o accesible.
2. Crea el esquema ejecutando `bdpython.sql` en MySQL. El script define usuarios, empleados, roles, departamentos, proyectos, asignaciones y registros de horas.
3. Instala los paquetes usados por el código:

   ```bash
   python -m pip install mysql-connector-python bcrypt pwinput
   ```

4. Configura los datos de conexión de MySQL que usa `vista/menuPrincipal.py` y `modelo/bd.py` para tu entorno. No guardes contraseñas reales en Git.
5. Inicia el menú con:

   ```bash
   python app.py
   ```

La aplicación requiere que el servidor y el esquema de base de datos estén disponibles; el repositorio no incluye un archivo de dependencias de Python.

## Estructura

- `app.py`: punto de entrada.
- `vista/menuPrincipal.py`: menú y flujos interactivos.
- `modelo/`: conexión MySQL y modelos/lógica de usuarios, empleados, proyectos y reportes de horas.
- `bdpython.sql`: definición del esquema relacional.
