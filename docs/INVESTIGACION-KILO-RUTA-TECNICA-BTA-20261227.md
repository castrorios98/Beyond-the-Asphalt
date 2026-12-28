# Investigación técnica prioritaria — Beyond the Asphalt (BTA)
Fecha: 27 de diciembre de 2026  
Tipo: encargo de investigación y diagnóstico; no autoriza implementación.

## 1. Objetivo

Determinar la ruta técnica más corta, verificable y de bajo riesgo para avanzar BTA desde el estado documental actual hacia dos resultados concretos:

1. Un flujo de producción de activos 3D reproducible y con licencias claras: herramienta de creación → GLB → importación Godot 4.8 → APK.
2. Un mundo abierto móvil construido por sectores/celdas, con carga y descarga controladas, persistencia correcta y rendimiento medible en los dispositivos objetivo.

No repetir una auditoría general ni entregar únicamente una lista de recomendaciones. La investigación debe terminar en decisiones técnicas justificadas, una secuencia de hitos y criterios verificables de aceptación.

## 2. Punto de partida y límites conocidos

La auditoría comunicada el 27-12-2026 se basó en la revisión de la base `dabe70e` y reportó:

- El APK 0.0.7 no estaba disponible en el repositorio inspeccionado; el binario no quedó verificado.
- No se encontró un artefacto GLB en el material revisado.
- Las licencias y el flujo real Sculta/Three.js/GLB→Godot no estaban documentados.
- Se prepararon protocolos Motorola y Lenovo, pero no se ejecutaron.
- Se reportaron 12 bloqueos priorizados.
- No se realizaron pruebas físicas en esa auditoría.

Esto no demuestra que los archivos no existan en otra carpeta o rama local. Deben distinguirse: no encontrado en la fuente consultada, no disponible localmente, no inspeccionado y verificado. No presentar el APK 0.0.7 como verificado mientras no se localice el binario y se contraste su hash.

El proyecto tiene como dirección Godot 4.8, Android/teléfonos y tablets, y una región ficticia que conecta ciudad, costa y montaña. El estudio previo de Sculta y Three.js fue documental; no asumir que estén integrados ni que exista una cadena de producción funcional.

## 3. Línea A — comprobar activos, herramientas y licencias

### A1. Inventario con evidencia

Inspeccionar el repositorio remoto y el estado local del proyecto que esté disponible en el entorno de trabajo. Registrar:

- Repositorio, rama, commit exacto, estado limpio/modificado y ruta raíz del proyecto.
- APKs encontrados: ruta exacta, tamaño, fecha, SHA-256, package/application ID, arquitectura, firma y versión declarada. No reconstruir ni modificar el APK.
- Activos 3D: `.glb`, `.gltf`, texturas, materiales, escenas Godot, archivos fuente y scripts de generación/importación.
- Evidencia de uso real de Sculta, Three.js o cualquier otra herramienta: dependencias, comandos, scripts, commits y artefactos producidos.
- Licencias y avisos de cada herramienta, dependencia, modelo, textura, sonido y recurso externo relevante.

No inferir que una herramienta está integrada por aparecer en un documento, una dependencia transitiva o una idea de diseño.

### A2. Decidir si Sculta y Three.js deben formar parte del flujo

Investigar la versión actual de Sculta y sus capacidades reales de modelado y exportación GLB. Confirmar formatos, jerarquía de nodos, transformaciones, unidades, orientación de ejes, materiales PBR, UVs, texturas, mallas múltiples, colisiones y límites conocidos.

Evaluar por separado:

- Sculta → GLB → Godot 4.8, sin Three.js.
- Sculta → GLB → revisión/transformación auxiliar con Three.js → Godot.
- Una alternativa abierta más simple, solo si resuelve una carencia demostrada.

Para Three.js, explicar qué función concreta cumpliría y qué complejidad/dependencia añade. No mantenerlo en la arquitectura solo por estar estudiado.

### A3. Auditoría de licencias y procedencia

Verificar las licencias vigentes en los repositorios y versiones exactas utilizadas. Separar claramente:

- licencia del programa/herramienta;
- licencia de bibliotecas y dependencias;
- derechos/licencia de los archivos generados;
- licencias de modelos, texturas y otros recursos importados;
- obligaciones de atribución, avisos, distribución del código modificado y demás condiciones aplicables.

Analizar específicamente el efecto de GPL-3.0-or-later de Sculta sobre el uso de la herramienta y sobre la distribución de los activos generados. No declarar que los GLB quedan automáticamente bajo GPL ni que están automáticamente exentos: fundamentar el análisis en los textos de licencia y distinguir conclusión técnica de cuestión que requeriría asesoría jurídica.

Entregar una matriz de procedencia/licencia por componente y marcar cada elemento como verificado, inferido o pendiente.

### A4. Compatibilidad técnica con Godot 4.8

Contrastar la salida real de las herramientas con el importador glTF 2.0 de Godot 4.8. Documentar:

- qué se conserva y qué se pierde al importar;
- unidades, ejes, escalas y pivotes;
- jerarquías y nombres;
- materiales, texturas, UVs y normales;
- animaciones, esqueletos y colisiones, si aplican;
- tamaños de archivo y costes de importación;
- ajustes del importador que sean pertinentes para Android.

No afirmar que el pipeline funciona hasta encontrar un GLB real y evidencia de su importación. Si no existe artefacto, especificar el caso mínimo que debería producirse posteriormente, sin generarlo en este encargo.

## 4. Línea B — arquitectura viable de mundo abierto Android

Inspeccionar el código y las escenas existentes. Determinar si el mundo está organizado como una escena monolítica, sectores, tiles, chunks u otra estructura. Identificar qué sistemas dependen de que un sector permanezca cargado.

Proponer una arquitectura mínima de carga/descarga espacial que cubra:

- división de ciudad, costa y montaña en celdas/sectores;
- carga anticipada según posición y velocidad del vehículo;
- descarga segura y límites de memoria;
- LOD, culling y uso de instancias;
- colisiones y física al entrar/salir de sectores;
- continuidad de carreteras y límites entre sectores;
- persistencia de vehículos, combustible, dinero, misiones, objetos y estado del mundo;
- GPS/rutas cuando un destino o tramo aún no esté cargado;
- recuperación tras guardar, cerrar y volver a abrir.

Estudiar qué renderer de Godot 4.8 corresponde a los dispositivos objetivo (Mobile o Compatibility) a partir de las características documentadas y del código real. No decidirlo por preferencia ni cambiar el renderer. Separar mejoras que pueden aplicarse por configuración/diseño de las que exigirían cambios de arquitectura.

Entregar una matriz de riesgos: problema actual demostrado, evidencia/ruta de archivo, impacto, severidad, solución candidata y coste/riesgo de regresión.

## 5. Línea C — rendimiento y siguiente hito verificable

Diseñar una línea base para Motorola Edge 50 Pro y Lenovo Idea Tab, sin dar por conocidas especificaciones exactas de la tablet si no se han comprobado. Definir una escena/circuito representativo y mediciones reproducibles:

- FPS promedio y percentiles bajos (1% low y 0,1% low si la herramienta permite medirlos);
- frame time, picos y stutter;
- RAM, memoria gráfica y tamaño del APK;
- tiempos de carga y descarga de sectores;
- tiempo de arranque y recuperación;
- temperatura/limitación térmica en sesiones prolongadas;
- persistencia de economía, misiones y posición;
- estabilidad al atravesar límites de sectores.

Los umbrales deben proponerse como objetivos de ensayo, no como resultados alcanzados. Explicar cómo medir cada indicador y qué herramienta o log produce la evidencia. No inventar datos de rendimiento.

Recomendar un solo siguiente hito acotado, con:
1. objetivo y alcance;
2. dependencias reales;
3. archivos/escenas implicados;
4. pasos técnicos propuestos;
5. pruebas automatizadas y manuales;
6. criterios PASS/FAIL;
7. riesgos y plan de reversión;
8. qué autorización adicional necesitaría antes de ejecutarse.

## 6. Entregables exigidos

Preparar un informe con:

- resumen ejecutivo de una página;
- inventario de evidencia y commit/rama examinados;
- matriz Sculta/Three.js/GLB/Godot y matriz de licencias;
- diagnóstico de mundo abierto y mapa de dependencias;
- comparación de alternativas con coste, riesgo, rendimiento esperado y mantenimiento;
- decisión recomendada y alternativas descartadas con motivo;
- plan por hitos, ordenado por dependencias;
- protocolo reproducible de validación Motorola/Lenovo;
- bloqueos que dependen del propietario o de artefactos que no estén disponibles;
- bibliografía con enlaces directos a fuentes primarias, versión y fecha de consulta.

Cada conclusión debe enlazar al archivo/ruta, símbolo, commit, prueba o documentación externa que la respalda. Etiquetar evidencia: inspeccionado directamente, prueba reproducida, reportado por terceros, inferencia o no disponible.

## 7. Fuentes iniciales que deben verificarse

- Godot 4.8 — formatos 3D: https://docs.godotengine.org/en/4.8/tutorials/assets_pipeline/importing_3d_scenes/available_formats.html
- Godot 4.8 — renderizadores: https://docs.godotengine.org/en/4.8/tutorials/rendering/renderers.html
- Godot 4.8 — optimización 3D: https://docs.godotengine.org/en/4.8/tutorials/performance/optimizing_3d_performance.html
- Godot 4.8 — exportación Android: https://docs.godotengine.org/en/4.8/tutorials/export/exporting_for_android.html
- Sculta — repositorio y licencia: https://github.com/wrong-nebula/sculta
- Sculta — referencia de formatos: https://github.com/wrong-nebula/sculta/blob/main/docs/reference/language-and-formats.md
- Three.js — repositorio y licencia: https://github.com/mrdoob/three.js

Usar versiones y documentos vigentes a la fecha de investigación; estas referencias son puntos de partida, no sustituyen la comprobación de la versión utilizada en BTA.

## 8. Límites de autorización

Este encargo autoriza únicamente investigación documental e inspección de repositorios/archivos ya disponibles en el entorno.

NO autoriza:
- modificar código, escenas, recursos ni configuraciones;
- crear activos o GLB, reconstruir el juego o generar APK;
- instalar, actualizar o descargar herramientas/dependencias;
- conectar, instalar o ejecutar pruebas en Motorola o Lenovo;
- comprar servicios, recursos, licencias o hardware;
- hacer push, merge, release, publicación o despliegue;
- presentar protocolos propuestos como pruebas realizadas.

No abrir una rama de implementación. Entregar el informe en una carpeta local separada, con inventario de archivos y SHA-256SUMS. La investigación no convierte ningún estado NO-GO en GO.

## 9. Criterio de éxito

La investigación será útil solo si permite decidir, con evidencia, cuál es el pipeline de activos menos complejo y legalmente utilizable, qué bloquea el mundo abierto móvil y cuál es el siguiente hito verificable. Repetir el estado conocido o entregar una lista genérica de optimizaciones no satisface el encargo.
