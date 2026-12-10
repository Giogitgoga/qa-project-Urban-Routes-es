# 📋 Documentación QA — Urban Routes

## 1. Cobertura y Técnicas de Diseño Aplicadas
Para garantizar la calidad funcional y de interfaz de **Urban Routes**, se diseñaron casos de prueba aplicando técnicas de caja negra:
* **Partición de Equivalencia y Valores Límite:** Validación de direcciones de origen/destino, longitud del número telefónico, formato de tarjeta de crédito (16 dígitos) y código CVV (3 o 4 dígitos).
* **Pruebas de Flujo End-to-End (E2E):** Selección de ruta, elección de tarifa *Comfort*, verificación mediante código SMS interceptado, vinculación de método de pago, mensaje al conductor, solicitud de manta/pañuelos, pedido de 2 helados y espera del modal de asignación de conductor.
* **Pruebas Negativas:** Campos obligatorios vacíos, caracteres no numéricos en teléfono/tarjeta y botones deshabilitados antes de completar los requisitos.

## 2. Resumen de Escenarios Automatizados (`main.py`)
| ID | Escenario de Prueba | Resultado Esperado | Estado |
| :--- | :--- | :--- | :---: |
| TC-01 | Configurar dirección de origen y destino | Se despliega el selector de modos y tarifas | ✅ Pass |
| TC-02 | Seleccionar tarifa *Comfort* | La tarifa queda activa y habilita requisitos adicionales | ✅ Pass |
| TC-03 | Rellenar y confirmar número de teléfono | Se recibe código SMS y el número queda registrado | ✅ Pass |
| TC-04 | Agregar tarjeta de crédito | La tarjeta queda vinculada como método de pago activo | ✅ Pass |
| TC-05 | Escribir mensaje para el conductor | El texto permanece guardado en el campo de comentario | ✅ Pass |
| TC-06 | Pedir manta y pañuelos | El interruptor de requisitos queda activado | ✅ Pass |
| TC-07 | Pedir 2 helados | El contador de helados muestra `2` | ✅ Pass |
| TC-08 | Buscar taxi y esperar asignación | Aparece el modal de búsqueda y luego los datos del conductor | ✅ Pass |

## 3. Gestión de Defectos (Jira)
Las incidencias detectadas durante las pruebas exploratorias y de interfaz (alineación de elementos en vista móvil, mensajes de validación en campos límite y tiempos de carga del modal) fueron documentadas en **Jira** con severidad, prioridad, pasos de reproducción y evidencias visuales.