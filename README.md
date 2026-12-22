# STARK MULTIVERSO
Proyecto educativo para aprender Git, GitHub Actions e integración continua.

## Objetivo
Controlar las modificaciones realizadas en los distintos universos de los Vengadores.

## Tecnologías
- Git
- GitHub
- Python
- GitHub Actions

## Ejecutar
python multiverso.py

## Pruebas
python -m unittest discover -s tests -v

## Estado
Proyecto completado.


# GitHub Actions — Automatizando el Multiverso de los Vengadores

## PARTE 1. Construcción del proyecto

Para arrancar el proyecto desde cero en local y conectarlo con GitHub, seguí los siguientes pasos:

1. **Creación del repositorio remoto:** Creé el repositorio público `stark-multiverso-actions` en GitHub sin `README` ni `.gitignore` iniciales para subir toda la estructura directamente desde mi equipo.

   ![Creación del repositorio en GitHub](img/1.png)

2. **Estructura de carpetas y archivos:** Inicialicé Git en local (`git init` en la rama `main`) y organicé el proyecto con las carpetas `.github/workflows/` (donde irá la automatización), `heroes/`, `tests/`, el script principal `multiverso.py`, `README.md` y `.gitignore` (para evitar subir `__pycache__/` o archivos temporales de Python).

   ![Estructura de carpetas del proyecto](img/1.1.png)

3. **Programación y prueba local de `multiverso.py`:** Implementé el diccionario inicial de universos (`Tierra-616`, `Tierra-838` y `Tierra-199999`) junto con las funciones para consultar, contar, añadir y comprobar héroes.

   ![Código de multiverso.py](img/1.2.png)

   Al ejecutar `python multiverso.py` desde la terminal comprobé que el recuento inicial de cada universo funcionaba correctamente:

   ![Ejecución local en consola](img/1.3.png)

4. **Primer commit y subida a GitHub:** Añadí los archivos al área de preparación, realicé el primer commit y vinculé el repositorio remoto para subir la rama `main`.

   ![Commit inicial y push a GitHub](img/1.4.png)


## PARTE 2. Programación de pruebas automáticas

Para comprobar automáticamente que las funciones de `multiverso.py` devuelven lo esperado y no se rompen con cambios futuros, seguí estos pasos:

1. **Creación de las pruebas unitarias:** Escribí la clase `TestMultiverso` en `tests/test_multiverso.py` usando `unittest`, incluyendo `setUp()` para restaurar los universos antes de cada prueba y 5 tests (`test_contar_heroes`, `test_obtener_heroes`, `test_agregar_heroe`, `test_evitar_duplicados` y `test_universo_inexistente`).

   ![Código de tests/test_multiverso.py](img/2.png)

2. **Ejecución local de las pruebas:** Lancé `python -m unittest discover -s tests -v` desde la raíz del proyecto y comprobé que los 5 tests pasaron (`Ran 5 tests in 0.001s` — `OK`).

   ![Ejecución correcta de los 5 tests en consola](img/2.1.png)

3. **Commit y subida a GitHub:** Añadí los cambios, hice el commit `"Añadidas pruebas de seguridad del multiverso"` y ejecuté `git push` para actualizar la rama `main` en el repositorio remoto.

   ![Commit y push de las pruebas unitarias](img/2.2.png)


## PARTE 3. Nuestro primer GitHub Action

Para que GitHub ejecute automáticamente las pruebas cada vez que subo cambios o abro una *Pull Request*, seguí estos pasos:

1. **Creación del workflow YAML:** Configuré el archivo `.github/workflows/stark-ci.yml` con el workflow `STARK Control del Multiverso`, activado ante eventos `push` a `main`, `pull_request` hacia `main` y `workflow_dispatch` (ejecución manual). El job `comprobar-multiverso` corre sobre `ubuntu-latest`, descarga el código (`actions/checkout@v6`), instala Python 3.12 (`actions/setup-python@v6`) y lanza `python -m unittest discover -s tests -v`.

   ![Archivo .github/workflows/stark-ci.yml en VS Code](img/3.1.png)

2. **Subida del workflow a GitHub:** Añadí el archivo YAML al repositorio, hice el commit `"Creado sistema automatico STARK-CI"` y lo subí a la rama `main` con `git push`.

   ![Commit y push del workflow STARK-CI](img/3.3.png)

3. **Ejecución automática y prueba manual en Actions:** Comprobé en la pestaña **Actions** que el workflow se disparó automáticamente tras el `push` y finalizó en verde. Después probé el disparador `workflow_dispatch` lanzando una ejecución manual sobre `main` desde **Run workflow**.

   ![Ejecuciones en GitHub Actions y disparo manual](img/3.4.png)

### Preguntas
1. **¿En qué ordenador se han ejecutado las pruebas?** En un *runner* (máquina virtual) en la nube gestionado por GitHub, en concreto un entorno Linux (`ubuntu-latest`), no en mi PC.
2. **¿Hemos necesitado tener nuestro ordenador encendido después del push?** No, porque una vez subidos los cambios a GitHub el workflow se ejecuta en los servidores de GitHub Actions.
3. **¿Qué sucedería si Python no estuviera correctamente instalado?** El paso de ejecución de pruebas fallaría (por ejemplo, con error de comando no encontrado o de versión) y el job terminaría en rojo marcando el workflow como fallido.
4. **¿Qué diferencia existe entre `run` y `uses`?** `run` ejecuta directamente comandos de terminal o scripts dentro del *runner* (como `python -m unittest ...`), mientras que `uses` reutiliza una acción ya empaquetada y publicada (como `actions/checkout@v6` o `actions/setup-python@v6`).

## PARTE 4. El multiverso se rompe

Para comprobar que **STARK-CI** detecta errores antes de integrar código defectuoso en `main`, simulé un sabotaje de Ultrón siguiendo todo el flujo de ramas y *Pull Requests*:

1. **Creación de la rama `feature/ultron`:** Actualicé la rama `main` en local y creé una rama independiente llamada `feature/ultron` para aislar los cambios.

   ![Creación de la rama feature/ultron](img/4.png)

2. **Introducción del fallo lógico en `multiverso.py`:** Modifiqué la función `contar_heroes(universo)` sumándole `+ 1` al total real (`return len(obtener_heroes(universo)) + 1`), provocando que siempre devuelva un héroe de más.

   ![Modificación defectuosa de contar_heroes en multiverso.py](img/4.1.png)

3. **Detección local del error con `unittest`:** Ejecuté `python -m unittest discover -s tests -v` y fallaron dos pruebas (`test_contar_heroes` y `test_evitar_duplicados`) con `AssertionError: 4 != 3` (`FAILED (failures=2)`).

   ![Fallo de las pruebas unitarias en consola local](img/4.2.png)

4. **Publicación de la rama en GitHub:** Registré el cambio con el commit `"Ultron modifica el contador del multiverso"` y subí la rama con `git push -u origin feature/ultron`. Como el `push` no era sobre `main`, el workflow aún no se disparó.

   ![Commit y subida de la rama feature/ultron](img/4.3.png)

5. **Apertura de la *Pull Request*:** En GitHub abrí una *Pull Request* de `feature/ultron` hacia `main` titulada `"Ultron intenta modificar el contador de héroes"` explicando la modificación realizada.

   ![Comparación de cambios al crear la Pull Request](img/4.4.png)

6. **Detección automática del fallo en GitHub Actions:** Al abrirse la PR se activó el evento `pull_request` y **STARK Control del Multiverso** marcó la comprobación en rojo (`All checks have failed`), bloqueando visualmente la fusión antes de corregir el código.

   ![Pull Request con la comprobación de STARK-CI fallida](img/4.5.png)

7. **Reparación del código y verificación local:** Eliminé el `+ 1` de `contar_heroes(universo)` en `multiverso.py`, volví a pasar los 5 tests en local (`OK`) y subí el commit `"Corregido error introducido por Ultron"` a `feature/ultron`.

   ![Pruebas locales en verde y push de la corrección](img/4.6.png)

8. **Validación en verde y fusión a `main`:** El nuevo *push* reejecutó automáticamente STARK-CI sobre la PR #1 hasta dejar todas las comprobaciones en verde (`All checks have passed`), permitiendo fusionar los cambios de forma segura en `main`.

   ![Pull Request #1 con todas las comprobaciones superadas](img/4.7.png)

   ![Pruebas locales en verde y push de la corrección](img/4.8.png)

   ![Pruebas locales en verde y push de la corrección](img/4.9.png)

### Preguntas 
1. **¿Por qué GitHub ha considerado incorrecta la modificación?** 

Porque al abrirse la *Pull Request* hacia `main`, GitHub Actions ejecutó la batería de `unittest` y dos fallaron al recibir `4` héroes en `Tierra-616` en lugar de los `3` esperados (`AssertionError: 4 != 3`).

2. **¿Qué prueba ha detectado el problema?** 

Lo detectaron tanto `test_contar_heroes` como `test_evitar_duplicados` dentro de `tests/test_multiverso.py`, ya que ambas llaman a `contar_heroes("Tierra-616")` para comprobar que el resultado es `3`.

3. **¿Qué significa el código de salida 1 (Process completed with exit code 1)?** 

En sistemas Unix/Linux, un código de salida `0` indica que el comando terminó sin errores, mientras que cualquier valor distinto de cero (como `1`) indica que el proceso falló; al devolver `unittest` el código `1`, GitHub Actions marca ese paso y el *job* como fallidos.

## PARTE 5. Ampliar GitHub Actions

Para acercar **STARK-CI** a un flujo más realista, dividí la automatización en tres trabajos independientes en paralelo/dependencia y añadí la generación de un informe descargable:

1. **Creación del generador de informes:** Creé `generar_informe.py` en la raíz del proyecto para exportar a `informe_multiverso.txt` la fecha UTC, los héroes de cada universo y el total acumulado.

   ![Script generar_informe.py en VS Code](img/5.png)

2. **Exclusión del informe en `.gitignore`:** Añadí `informe_multiverso.txt` a `.gitignore` para no llenar el repositorio con copias temporales generadas en cada ejecución.

   ![Archivo .gitignore actualizado con informe_multiverso.txt](img/5.1.png)

3. **Workflow de 3 jobs en `stark-ci.yml`:** Sustituí el workflow anterior por una versión con `validar-codigo` (`py_compile`), `ejecutar-pruebas` (`unittest`) y `generar-informe` (con `needs` esperando a ambos y `actions/upload-artifact@v4` para publicar `informe-stark-multiverso`).

   ![Configuración de los jobs en .github/workflows/stark-ci.yml](img/5.2.png)

4. **Prueba local, commit y push a `main`:** Comprobé que `generar_informe.py` funcionaba en local, hice el commit `"STARK-CI incorpora validacion, pruebas e informes"` y subí los cambios a `main`.

   ![Generación local del informe y subida a main](img/5.3.png)

5. **Ejecución en GitHub Actions y artefacto:** Verifiqué en la ejecución #8 que los dos primeros *jobs* terminaron en verde y dispararon `Generar informe del multiverso`, dejando disponible el artefacto `informe-stark-multiverso` para descargar.

   ![Ejecución #8 en GitHub Actions con 3 jobs y artefacto](img/5.4.png)

   ![Ejecución #8 en GitHub Actions con 3 jobs y artefacto](img/5.5.png)

### Preguntas
1. **¿Por qué los dos primeros jobs pueden ejecutarse al mismo tiempo?** 

Porque `validar-codigo` y `ejecutar-pruebas` no tienen `needs` entre sí y corren en *runners* separados, así que GitHub Actions puede paralelizarlos.

2. **¿Qué ocurre si `ejecutar-pruebas` falla? ¿Se genera el informe?** 

Como `generar-informe` depende de `ejecutar-pruebas` mediante `needs`, si las pruebas fallan el tercer *job* se omite por defecto y no se genera ni publica el artefacto.

3. **¿Qué función tiene `needs`?** 

Define dependencias entre *jobs* para controlar el orden de ejecución y evitar que un paso posterior (como empaquetar el informe) arranque si los anteriores no han terminado bien.

4. **¿El archivo de informe se ha subido al repositorio mediante un commit?** 

No, porque está excluido en `.gitignore` y solo existe como artefacto temporal descargable desde la ejecución de GitHub Actions.


## PARTE 6. Integrarla práctica anterior de ramas Git

Para integrar una nueva realidad sin tocar directamente `main`, creé una rama, añadí `Tierra-120703`, actualicé las pruebas y fusioné mediante *Pull Request*:

1. **Rama y cambios en código/tests:** Creé `feature/universo-spiderman`, añadí `Tierra-120703` en `multiverso.py` y actualicé `setUp()` junto con `test_universo_spiderman` en `tests/test_multiverso.py`.

   ![Rama feature/universo-spiderman](img/6.png)
   ![Universo Tierra-120703 en multiverso.py](img/6.1.png)
   ![Prueba y setUp en test_multiverso.py](img/6.2.png)

2. **Pruebas locales, commit y subida:** Verifiqué los 6 tests en verde (`OK`), hice el commit `"Añadido universo alternativo de Spider-Man"` y publiqué la rama.

   ![6 pruebas unitarias en verde](img/6.3.png)
   ![Commit y push de feature/universo-spiderman](img/6.4.png)

3. **Pull Request, fusión y sincronización:** Revisé el diff, abrí y fusioné la PR #2 tras pasar los 3 *jobs* de STARK-CI, y actualicé `main` en local.

   ![Comparación de cambios antes de la PR](img/6.5.png)
   ![Pull Request #2 fusionada](img/6.6.png)
   ![Sincronización de main con git pull](img/6.7.png)


## PARTE 7. Activar protección de ramas

Para evitar que se suba código defectuoso directamente a `main` sin pasar las pruebas, configuré una regla de protección (*branch ruleset*) desde los ajustes del repositorio:

1. **Creación del *ruleset* `proteger-main-stark-ci`:** En *Settings → Rules → Rulesets* activé la regla apuntando a la rama `main`, exigiendo *Pull Request* antes de fusionar (*Require a pull request before merging*) y marcando como obligatorios los *checks* de **STARK-CI** (`Validar sintaxis Python` y `Ejecutar pruebas unitarias`).

   ![Ruleset proteger-main-stark-ci activo en main](img/7.png)
   ![Comprobaciones obligatorias de STARK-CI configuradas](img/7.1.png)
