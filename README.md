# Tarea 15 · Mi primer módulo - Adrián Sande Domínguez

## NOTA - No leí en su momento el mensaje que tenían que tener los commits, por eso hay una serie de ellos con otro nombre. No comprendí bien si los commits tenían que ir sobre todo el proyecto o solo sobre los elementos modificados/añadidos. A partir del ejercicio 2 me decanté por hacerlos únicamente en los elementos que se manejarono, mientras que los otros se quedan los hitos anteriores (al readme no le añadí ningún hito).

### EJERCICIO 1. ENTORNO Y ESQUELETO. captura del compose con el bind mount y de la salida de cat /etc/odoo/odoo.conf dentro del contenedor; del ls -l con los ficheros a tu nombre; y del módulo instalado en Aplicaciones con su ventana de información. Haz commit con el mensaje Hito 1

Nombre del contenedor:

![nombre_contenedor](capturas/docker-ps.png)

**salida de cat /etc/odoo/odoo.conf dentro del contenedor**

![comprobación_lectura](capturas/docker-exec.png)

Comprobación de que el servicio ve la carpeta montada:

![comprobacion_addons](capturas/carpeta_montada.png)

Creación de la base de datos:

![creacion_BD](capturas/base-de-datos.png)

Base de datos creada:

![BD_creada](capturas/creacion.png)

Modo desarollador activado (se ve en el escarabajo):

![Modo_desarrollador](capturas/desarrollador.png)

Ejecución de Scaffold:

![generación_scaffold_terminal](capturas/scaffold.png)

Estructura de extra-addons:

![ectructura_extra-addons](capturas/estrcutura.png)

Permisos de lectura y escritura para Odoo:

![Permiso-lectura/escritura](capturas/permisos.png)

Permisos para que la carpeta sea del usuario del sistema:

![carpeta_usuario](capturas/carpeta.png)

**ls -l con los ficheros a nombre del usuario:**

![comprobacion_permisos](capturas/comprobacion.png)

**Módulo instalado:**

![modulo_activado](capturas/activado.png)

Actualización de aplicaciones:

![actualizar_aplicaciones](capturas/actualizar.png)

Módulo con nombre y apellido y en el apartado del autor:

![modulo_creado/actualizado.png](capturas/modulo.png)

**Compose con el bind mount:**

![compose_actualizado.png](capturas/compose.png)

### EJERCICIO 2. MODELO. captura de la tabla con sus columnas en pgAdmin y de la ficha del modelo en Ajustes → Técnico → Estructura de la base de datos → Modelos, donde se vean los campos. Commit Hito 2

Actualización del módulo:

![actualizacion_modulo](capturas/actualizacion.png)

Log sin errores:

![log_sin_errores](capturas/log.png)

**Tabla con columnas correspondientes en PgAdmin:**

![columnas_PgAdmin](capturas/pgadmin.png)

**Modelo de parguela.reparaciones:**

![modelo_parguela.reparaciones](capturas/parguela.reparaciones.png)

**Columnas correspondientes en Odoo:**

![modelos_parguela.plus](capturas/modelos.png)

### EJERCICIO 3. PANTALLAS. captura del menú Taller en el menú de aplicaciones; de la lista con las tres reparaciones; del formulario de REP-001; y del aviso al guardar sin cliente. Commit Hito 3.

**Menú de taller:**

![menu_talleres](capturas/formulario.png)

Campos obligatorios:

![campos_obligatorios_taleres-nuevo](capturas/campos_obligatorios.png)

**Aviso si no se insertan:**

![mensaje de error](capturas/alerta.png)

**3 reparaciones:**

![creacion_completada_tablas_talleres](capturas/creacion_tablas.png)

**Formulario REP-001:**

![formulario-rellenado-con-campos.png](capturas/formulario-rellenado.png)

**Formulario rellenado:**

![formulario-rellenado-con-campos.png](capturas/formulario-rellenado.png)

### EJERCICIO 4. BÚSQUEDA Y CICLO. captura de la lista filtrada por Pendientes, de la lista agrupada por Estado, de pgAdmin sin la tabla después de desinstalar y del módulo instalado otra vez. Commit Hito 4

Filtrado por número de serie:

![busqueda_filtro_talleres](capturas/busqueda.png)

**Filtrado por pendiente y agrupado por estado:**

![filtro/agrupacion](capturas/parametros.png)

![parametros2.png](capturas/parametros2.png)

**Desinstalación del módulo:**

![desinstalar_modulo](capturas/desinstalar.png)

![mensaje_desinstalado](capturas/advertencia.png)

Módulo desinstalado:

![confirmacion_desinstalación](capturas/confirmacion.png)

**PgAdmin después de desinstalar (ya no aparece la tabla):**

![desaparición_tabla](capturas/eliminado.png)

Ya no aparece en el menú desplegable:

![menu_desaparecido](capturas/menu.png)

Se volvió a instalar. No hay contenido.

![elementos_borrados](capturas/limpieza.png)

Creación de formulario de nuevo:

![creación_de_nuevo](capturas/creacion1.png)

### TABLA DE INCIDENCIAS

| Error                                                                         | Causa                                                                                                               | Solución                                                                 |
|-------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Sintaxis en el fichero CSV                                                    | Al copiar y pegar directamente tuve un salto de línea que hacía que fallara la lectura del fichero                  | Eliminé este elemento sobrante para que la estructura fuera correcta     |
| Sintaxis en el fichero __manifest__.py                                        | Al copiar y pegar directamente no tuve las sangrías de texto necesarias haciendo que fallara la lectura del fichero | Añadí manualmente las necesarias                                         |
| No aparece el módulo                                                          | Al entrar en Odoo y buscarlo no se habían aplicado los cambios                                                      | Reinicié el contenedor y ya se vio                                       |
| La tabla en pgAdmin solo mostraba 5 columnas | pgAdmin no actualiza su lista de columnas automáticamente cuando Odoo modificó la base de datos                     | Clic derecho sobre la tabla -> Refresh para que se aplicaran los cambios |

### DECLARACIÓN DE USO DE IA

He utilizado la IA "Gemini" para ayudarme en la realización de los procedimientos requeridos en esta práctica. Me he apoyado en ella principalmente para entender lo que se añadía en los ficheros. Mas allá de eso siguiendo cada punto paso por paso no tuve muchos errores. En los mencionados en la tabla de incidencias le pedí a la IA que me diera ejemplos básicos de estos ficheros para asegurarme de que la sintaxis estaba bien escrita. Además de esto la utilicé para comprobar la ortografía y expresión. 


