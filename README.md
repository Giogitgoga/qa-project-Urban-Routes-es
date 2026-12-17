# Suite de Pruebas Automatizadas - Urban Routes
 
## Descripción del Proyecto
Este proyecto contiene una suite de pruebas automatizadas de extremo a extremo (E2E) diseñadas para validar la funcionalidad principal de la plataforma **Urban Routes**. Urban Routes es una plataforma web orientada a la planificación de desplazamientos que construye rutas para distintos medios de transporte y calcula de forma estimada tanto la duración como el costo de cada trayecto.
Como parte de mi formación como QA Junior, este proyecto me permitió estructurar pruebas enfocadas en el recorrido del usuario, verificar la consistencia de los datos mostrados en pantalla y detectar posibles fallos en la interacción de los flujos principales mediante pruebas manuales y automatización con Python, Selenium y Pytest.
En este repositorio documenté y validé los flujos clave de la aplicación para asegurar que el cálculo de rutas, tarifas y tiempos de traslado sea confiable para el usuario.
## Tecnologías y Técnicas Utilizadas
- **Lenguaje de Programación:** Python 3.x
- **Herramienta de Automatización Web:** Selenium WebDriver
- **Framework de Pruebas:** Pytest
- **Patrón de Diseño:** Page Object Model (POM)
- **Sincronización:** Esperas explícitas (`WebDriverWait` y `expected_conditions`)
- **Estrategias de Localización:** By.ID, By.XPATH, By.CLASS_NAME y By.CSS_SELECTOR
- **Control de Versiones:** Git y GitHub
 
## Estructura del Proyecto
* `data.py` — Datos de prueba, credenciales de configuración, rutas y URL del servidor.
* `helpers.py` — Funciones auxiliares para interceptar y recuperar el código de confirmación SMS.
* `pages.py` — Localizadores y métodos de interacción de la interfaz aplicando el patrón Page Object Model (POM).
* `main.py` — Suite completa de pruebas automatizadas E2E con Pytest.


