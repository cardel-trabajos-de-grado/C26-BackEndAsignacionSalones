# BackEndAsignacionSalones

Servidor que recibe la programación académica y la disponibilidad de los docentes, y devuelve un horario con salones asignados.

| | |
|---|---|
| Trabajo de grado | Herramienta para la asignación de salones en la Universidad del Valle sede Tuluá |
| Autor | Jhojan Alexander Velasquez Erazo |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2022 |
| Repositorios del trabajo | [C26-Asignacion-de-Salones](https://github.com/cardel-trabajos-de-grado/C26-Asignacion-de-Salones) (primeros modelos e interfaz web), [C26-BackEndAsignacionSalones](https://github.com/cardel-trabajos-de-grado/C26-BackEndAsignacionSalones) (servidor y modelos posteriores) |
| Repositorio original | [JAlexanderVelasquez/BackEndAsignacionSalones](https://github.com/JAlexanderVelasquez/BackEndAsignacionSalones) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C26-salones-web/ |

## De qué trata

El trabajo automatiza la asignación de horarios y salones de la sede Tuluá con programación por restricciones. El problema se dividió en dos modelos para mejorar el desempeño y facilitar las pruebas. Este repositorio ejecuta la versión más desarrollada de los modelos, de octubre de 2021. Los primeros modelos y la interfaz web están en el otro repositorio.

## Cómo funciona

| Método y ruta | Qué hace |
|---|---|
| `GET /api` | Responde un mensaje de prueba |
| `POST /api` | Calcula la asignación |

La petición `POST` es un formulario con tres campos: `csvProg` (programación académica), `csvDispo` (disponibilidad de los docentes) y `userEmail`. Los CSV se separan con punto y coma y se leen en codificación latin-1. Las columnas son las de los ejemplos que trae la rama [develop](https://github.com/cardel-trabajos-de-grado/C26-Asignacion-de-Salones/tree/develop/asignacion-salones/public) de la interfaz:

| Archivo | Columnas |
|---|---|
| Programación académica | `PLAN`, `JORNADA`, `SEMESTRE`, `CODIGO`, `NOMBRE`, `CEDULA`, `DOCENTE`, `INTENSIDAD`, `CUPO`, `SALON` |
| Disponibilidad | `CEDULA` y una columna por día, de `LUNES` a `SABADO` |

El cálculo sigue cuatro pasos:

1. Convierte los CSV en los archivos de datos `DataHorarios.dzn` y `DataSalones.dzn`.
2. Resuelve `Horarios.mzn`, que ubica cada asignatura en las 96 franjas de la semana, de lunes a sábado.
3. Pasa ese horario a `Salones.mzn`, que asigna un salón a cada clase.
4. Arma `Asignacion.csv`, lo devuelve como tabla HTML y lo envía al correo indicado.

| Modelo | Restricciones | Objetivo |
|---|---|---|
| `Horarios.mzn` | Intensidad y jornada de cada asignatura, bloques de horas seguidas, disponibilidad del docente, sin cruces para el docente ni entre asignaturas del mismo programa y semestre | Minimizar las clases entre 12 y 14 horas y a las 6 de la mañana |
| `Salones.mzn` | Capacidad y recurso del salón, un solo salón por clase, mismo salón en horas seguidas | Maximizar los salones libres |

Los datos de salones están en el código: 24, con su capacidad y su recurso (sala de sistemas o video beam).

## Tecnologías

Python, Flask 2.0.1, pandas 1.2.0, NumPy 1.19.1 y MiniZinc con el solucionador COIN-BC.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `app.py` | API, conversión de datos, ejecución de los modelos y correo |
| `Horarios.mzn`, `Salones.mzn` | Modelos de restricciones comentados |
| `DataHorarios.dzn`, `DataSalones.dzn` | Datos de ejemplo, con 20 asignaturas y 10 docentes en el de horarios |
| `requirements.txt` | Dependencias |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

1. Instalar MiniZinc y dejar la orden `minizinc` disponible en la terminal.
2. Instalar las dependencias con `pip install -r requirements.txt`. La lista incluye `pywin32` y `pypiwin32`, propios de Windows; `app.py` no los importa.
3. Configurar en la función `enviarEmail` la cuenta de Gmail que envía los resultados.
4. Ejecutar `python app.py` desde la raíz, porque los modelos y los datos se leen de la carpeta actual.

## Resultados

El documento del trabajo (sección 6.1.2) compara tres versiones del modelo de salones con tres solucionadores, en un caso de 20 salones, 64 horas semanales y 50 asignaturas. Gecode pasó de 1800 segundos sin hallar solución en dos de las versiones. Chuffed y COIN-BC resolvieron las tres en menos de 600. Chuffed tuvo el mejor tiempo, pero dio resultados erróneos con entradas mayores. Por eso el autor escogió COIN-BC, el solucionador que llama `app.py`, con la versión `SalonesCount`.

La encuesta de uso está en el README de [Asignacion-de-Salones](https://github.com/cardel-trabajos-de-grado/C26-Asignacion-de-Salones).

## Limitaciones

- El cálculo exige un equipo con más recursos que la máquina de AWS usada en el trabajo, de un núcleo y 1 GB de memoria, según el documento.
- Todas las peticiones escriben los mismos archivos de trabajo, por lo que dos cálculos simultáneos se mezclarían.
- Cambiar los salones exige editar `app.py`.
- El código no revisa si MiniZinc encontró solución antes de leer su salida.
- El repositorio no trae pruebas.

## Licencia

El repositorio no declara licencia.
