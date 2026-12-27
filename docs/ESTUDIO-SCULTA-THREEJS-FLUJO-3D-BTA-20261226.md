# Evaluación de Sculta y Three.js para producción 3D de Beyond the Asphalt

Fecha: 26 de diciembre de 2026.  
Tipo: evaluación técnica y propuesta de flujo de trabajo.  
Estado: documentación; no implica instalación, descarga, integración ni modificación del juego.

## 1. Decisión resumida

Sculta y Three.js pueden complementar el flujo de producción visual de Beyond the Asphalt (BTA), pero cumplen funciones diferentes y no sustituyen el motor del juego ni el proceso de creación de activos finales.

- **Three.js: candidato para prototipos visuales de escenarios y presentación.** Permite construir una escena 3D mediante JavaScript/TypeScript en el navegador, ajustar geometría, materiales, iluminación, niebla, agua, cámaras y movimiento, y comparar iteraciones manteniendo una cámara y una trayectoria constantes.
- **Sculta: candidato para geometría procedural y objetos técnicos.** Su lenguaje compacto, CLI y servidor MCP permiten describir piezas, generar geometría, inspeccionar y exportar modelos. Puede acelerar objetos modulares y prototipos de piezas, pero no debe asumirse que sustituye un flujo artístico completo de vehículos, personajes, UV, texturas, rigging o animación.
- **Godot 4.8 continúa siendo el motor de BTA.** Estas herramientas se consideran auxiliares de preproducción y generación de recursos. No se propone sustituir Godot ni ejecutar Three.js como motor de producción del juego.

La prioridad funcional sigue siendo validar la versión Android y cerrar las pruebas pendientes de BTA-007: conducción y mundo abierto, costa/taller, colisiones, rutas, GPS, persistencia y rendimiento físico. La experimentación visual no debe retrasar ese trabajo.

## 2. Contexto y restricciones propias de BTA

BTA es un juego original de conducción y exploración para Android y tablets, con una edición Windows posterior a la validación Android. Su dirección gráfica aprobada es realismo estilizado 3D: vehículos detallados, materiales cuidados, reflejos aparentes, costa, ciudad y montaña, iluminación natural, sombras suaves y carretera legible.

Condiciones que deben conservarse:

- Android es la plataforma prioritaria; la versión Windows definitiva viene después.
- El juego debe seguir siendo jugable sin conexión.
- Priorizar herramientas gratuitas y abiertas, recursos originales o con licencia compatible y coste externo cero.
- No introducir servicios, suscripciones, assets de pago, APIs de pago ni gastos sin autorización.
- No copiar vehículos, marcas, mapas, logotipos, escenarios, música ni activos protegidos de otros juegos.
- Mantener una experiencia móvil fluida. El objetivo de 30 FPS sostenidos en Motorola Edge 50 Pro y Lenovo Idea Tab debe comprobarse en esos dispositivos; los resultados de PC o emulador no lo demuestran.
- No asumir que una escena o modelo exportado se integra correctamente hasta probar importación, materiales, escala, orientación, pivotes, colisiones y rendimiento en Godot.
- No añadir dependencias al APK o al runtime solo para facilitar la producción de contenido.

BTA usa Godot 4.8 según la documentación de proyecto y entregas reportadas. El flujo de intercambio prioritario que debe evaluarse es glTF 2.0 / GLB, sujeto a validación de importación en la versión exacta de Godot utilizada.

## 3. Herramienta A: Sculta

Repositorio oficial: https://github.com/wrong-nebula/sculta  
Referencia CLI: https://github.com/wrong-nebula/sculta/blob/main/docs/reference/cli.md  
Licencia declarada por el repositorio: GPL-3.0.

### Qué aporta

Sculta es un modelador geométrico orientado a agentes, implementado en Rust, con lenguaje propio, CLI y servidor MCP. La ficha consultada el 26 de diciembre de 2026 describía un motor de aproximadamente 1,2 MB (el tamaño puede cambiar por versión y plataforma; no adoptar como garantía la cifra promocional de 1,7 MB). Su repositorio también ofrece un paquete JavaScript/WebAssembly.

Entre las capacidades documentadas se encuentran:

- Definición de piezas y operaciones geométricas mediante un DSL.
- Evaluación de scripts y generación de mallas.
- Render de previsualización y dibujos ortográficos SVG.
- Inspección y conversión de formatos 3D/2D.
- Exportación, entre otros, a GLB/glTF, OBJ, STL, 3MF, STEP y SVG.
- CLI y MCP para que un agente pueda invocar la herramienta de forma estructurada.
- Verificaciones geométricas y diagnósticos de malla disponibles en la CLI.

La salida GLB es el candidato principal para probar en BTA. STL es más propio de impresión 3D y no debe elegirse por defecto para activos de juego si se necesitan materiales, jerarquías o metadatos.

### Aplicaciones concretas en BTA

1. **Objetos modulares de escenario:** barreras, bolardos, conos, señales de formas originales, postes, mobiliario urbano, estructuras sencillas, piezas de talleres y elementos repetibles.
2. **Piezas técnicas de vehículos:** componentes geométricos sencillos como soportes, alerones conceptuales, rejillas, defensas o accesorios. No usar como fuente automática de modelos de vehículos completos ni asumir que genera una carrocería de calidad comercial.
3. **Prototipos de colisión y escala:** producir formas de prueba con dimensiones conocidas para verificar pivotes, colisiones y proporciones dentro de Godot.
4. **Variantes controladas:** generar familias de objetos con dimensiones parametrizadas y mantener scripts fuente para reproducibilidad.
5. **Documentación visual:** obtener vistas y planos de piezas para revisar geometría antes de incorporarla.

### Límites y riesgos

- La geometría correcta no equivale a un activo artístico terminado. BTA puede necesitar retopología, UV, materiales PBR, texturas, normal maps, niveles de detalle, pivotes y colisiones preparados específicamente.
- La exportación GLB debe comprobar conservación de nombres, jerarquía, origen, escala, orientación, normales y materiales.
- No asumir soporte de rigging, animación de vehículos o flujo completo de arte de personajes.
- La licencia GPL-3.0 exige revisar cuidadosamente el uso del programa, sus componentes y cualquier distribución de modificaciones o derivados. La licencia del ejecutable no convierte automáticamente los modelos generados en GPL; los derechos sobre cada salida deben revisarse según procedencia, términos y componentes utilizados. Registrar la licencia de la herramienta y la procedencia de cada activo.
- No instalar el servidor MCP ni añadirlo al entorno de desarrollo hasta aprobar un piloto aislado. MCP amplía la superficie de herramientas disponibles para el agente: limitar directorios y operaciones, no conceder acceso amplio al proyecto ni a credenciales.
- No aceptar automáticamente scripts o modelos generados. Revisar geometría, dimensiones, licencia, marcas accidentales, contenido y rendimiento.

## 4. Herramienta B: Three.js asistido por Claude

Documentación oficial: https://threejs.org/docs/  
Exportador oficial glTF: https://threejs.org/docs/pages/GLTFExporter.html

Three.js es una biblioteca JavaScript para gráficos 3D en navegador. No es un generador de video ni un motor de juego que BTA deba adoptar. En el flujo mostrado en el video, el agente escribe código que construye una escena 3D real; el resultado puede inspeccionarse, iterarse y renderizarse en el navegador.

### Aplicaciones concretas en BTA

1. **Prototipos de circuitos y carreteras:** probar curvas, anchuras, peraltes visuales, desniveles, barreras y composición del recorrido.
2. **Bloqueo de escenarios:** construir rápidamente una sección de costa, ciudad o montaña con terreno, carretera, río/mar, bosque y silueta urbana.
3. **Exploración de atmósfera:** comparar iluminación de mañana/tarde, niebla, profundidad, reflejos, agua y paletas ambientales.
4. **Cámaras y cinemáticas:** diseñar recorridos de cámara, planos de presentación de vehículos y transiciones visuales. La trayectoria y cámara fijas permiten comparar cambios entre iteraciones.
5. **Revisión de arte:** mostrar una maqueta interactiva a distintas alturas y ángulos antes de invertir tiempo en los activos finales.
6. **Exportación de escenas o recursos:** GLTFExporter puede generar glTF o GLB. La exportación debe probarse con la escena concreta y sus materiales, luces, cámaras y animaciones.

### Qué no resuelve

- Una escena de Three.js no se convierte automáticamente en una escena funcional de Godot.
- El navegador no representa el presupuesto de rendimiento del teléfono Android objetivo.
- Los materiales, luces, sombras, agua, niebla, shaders y postprocesado pueden verse diferentes al importarse en Godot.
- Una cinemática de cámara no implementa por sí misma lógica de juego, colisiones, navegación, streaming, física vehicular o IA.
- La exportación glTF debe inspeccionarse; no todas las funciones o extensiones del renderer se trasladan a Godot de forma idéntica.
- No es necesario que Three.js forme parte del APK ni del runtime de BTA. El uso propuesto es externo, como herramienta de prototipado.

## 5. Flujo de trabajo propuesto

El siguiente flujo es una propuesta para evaluar, no una implementación aprobada:

### Fase A — Prototipo visual externo

1. Definir una sección pequeña y representativa: por ejemplo, un tramo de carretera costera con una curva, vegetación, barreras y fondo montañoso.
2. Construir la escena de referencia en Three.js con geometría sencilla y una cámara fija.
3. Iterar por capas: terreno y carretera; estructuras; vegetación; materiales; iluminación y atmósfera; cámara.
4. Comparar cada versión desde la misma cámara y condiciones de iluminación para detectar mejoras reales, no solo cambios de encuadre.
5. Registrar dimensiones aproximadas, escala, orientación, referencias de materiales y elementos que deben convertirse en activos de Godot.

### Fase B — Geometría procedural puntual

1. Seleccionar uno o dos objetos modulares que sean apropiados para Sculta.
2. Crear scripts paramétricos reproducibles y exportar GLB.
3. Revisar la malla, dimensiones, pivote, orientación, normales, cantidad de polígonos y materiales.
4. Preparar colisión simplificada por separado cuando sea más eficiente que utilizar la malla visual.
5. Conservar fuente, exportación, licencia y ficha del activo.

### Fase C — Integración controlada en Godot

1. Trabajar en una rama y copia aisladas, sin reemplazar escenas o recursos existentes.
2. Importar los GLB en Godot 4.8 y comprobar escala, ejes, pivotes, jerarquía, materiales y texturas.
3. Configurar LOD, instanciación, colisiones simplificadas, compresión de texturas y límites de distancia según necesidad.
4. Medir antes y después en el mismo dispositivo, resolución, recorrido y renderizador.
5. Rechazar cualquier recurso que aumente excesivamente el tiempo de cuadro, memoria, tamaño de APK o temperatura.

### Fase D — Validación física

- Probar en Motorola Edge 50 Pro y Lenovo Idea Tab; no extrapolar de PC.
- Medir FPS y tiempos de cuadro (incluidos p95/p99), memoria, temperatura, estabilidad, carga de escena y tamaño de recursos.
- Confirmar que el mundo sigue siendo explorable y que la conducción, GPS, colisiones, guardado y controles no se regresionan.
- Mantener una calidad escalable por plataforma y dispositivo.
- No certificar el objetivo de 30 FPS sostenidos hasta tener mediciones físicas repetibles.

## 6. Piloto recomendado, cuando se autorice

El piloto debe ser pequeño, reversible y no bloquear el trabajo funcional actual.

**Piloto 1 — Three.js:** una maqueta de un solo tramo costero con carretera, curva, barreras, vegetación y montaña de fondo. El objetivo es evaluar velocidad de iteración visual, cámara fija, iluminación y exportación GLB.

**Piloto 2 — Sculta:** uno o dos objetos técnicos modulares (por ejemplo, barrera y poste/señal de diseño original). El objetivo es evaluar calidad de malla, pivotes, escala, exportación GLB e importación en Godot.

No construir todavía un mapa completo, flota de vehículos, tráfico, edificios detallados ni cinemáticas definitivas con estas herramientas. No se necesita instalarlas para aprobar esta evaluación documental.

### Criterios de aceptación

- Se puede reproducir el activo o escena a partir de fuentes conservadas.
- La licencia y procedencia del código y de cada recurso están registradas.
- GLB se importa correctamente en Godot 4.8.
- Escala, orientación, pivote, materiales, texturas y jerarquía son correctos.
- No se introducen dependencias innecesarias en el APK.
- El recurso mejora la presentación sin degradar de forma inaceptable FPS, tiempos de cuadro, memoria, temperatura o tamaño.
- Las pruebas de conducción, colisión, GPS, persistencia y funcionamiento offline siguen aprobadas.
- Se conserva la versión anterior y existe reversión sencilla.

## 7. Priorización para BTA

| Uso | Herramienta | Prioridad propuesta | Motivo |
|---|---|---:|---|
| Maquetas de costa, ciudad y montaña | Three.js | Alta | Permite explorar visualmente el estilo y la composición antes de producir activos finales. |
| Pruebas de carretera y cámara | Three.js | Alta | Ayuda a revisar curvas, recorrido y presentación con cámara constante. |
| Objetos modulares y piezas geométricas | Sculta | Media-alta | Puede automatizar geometría repetible y exportar GLB. |
| Vehículos completos y arte final | Flujo artístico dedicado / Godot | No delegar por defecto a Sculta | Requiere diseño, materiales, UV, detalle, optimización y revisión de identidad/licencias. |
| Cinemáticas definitivas | Godot, con prototipo externo opcional | Media | La cámara de Three.js sirve para idear; la secuencia final debe validarse en el juego. |
| Mundo abierto completo | Godot | No usar Three.js como runtime | La escena de navegador no sustituye mundo, física, navegación, streaming ni gameplay del motor. |

## 8. Seguridad, licencias y control de cambios

- No descargar, instalar ni ejecutar herramientas por el solo hecho de que este estudio las recomiende.
- No autorizar MCP con acceso general al disco, repositorio, credenciales o sistema. Cualquier futura conexión debe limitarse al directorio de trabajo y a operaciones necesarias.
- Revisar GPL-3.0 de Sculta y licencias de dependencias antes de incorporarlo al flujo; separar claramente licencia de herramienta y derechos de activos generados.
- Three.js se rige por su propia licencia y dependencias; conservar avisos de terceros. Verificar la versión concreta antes de adoptarla.
- Todo activo externo o generado debe tener registro de origen, autor/herramienta, versión, fecha, licencia, hash, cambios y destino dentro del juego.
- No incorporar modelos extraídos de juegos comerciales ni diseños que reproduzcan marcas o vehículos protegidos.
- No hacer commits, fusiones, publicaciones, despliegues, cambios de rama de producción ni instalaciones sin autorización específica.
- Mantener Godot 4.8 como motor documentado de BTA; cualquier cambio de motor requiere una evaluación independiente y aprobación.

## 9. Estado y siguiente paso

**Estado actual:** estudio documental completado. No se ha instalado Sculta, no se ha conectado su servidor MCP, no se ha creado una escena Three.js para BTA, no se han exportado GLB ni integrado recursos en Godot.

**Siguiente paso recomendado:** cuando se cierre la validación prioritaria de BTA-007 y se autorice un piloto, preparar primero una maqueta externa pequeña en Three.js y después una prueba de uno o dos objetos con Sculta. Comparar los resultados en Godot 4.8 y en los dos dispositivos Android objetivo. Si no mejora la calidad o el tiempo de producción dentro del presupuesto móvil, descartar el flujo sin afectar el proyecto.

## 10. Fuentes

- Sculta, repositorio oficial y licencia: https://github.com/wrong-nebula/sculta
- Sculta, referencia CLI y formatos: https://github.com/wrong-nebula/sculta/blob/main/docs/reference/cli.md
- Three.js, documentación oficial: https://threejs.org/docs/
- Three.js GLTFExporter: https://threejs.org/docs/pages/GLTFExporter.html
- BTA, concepto y requisitos: https://github.com/castrorios98/Beyond-the-Asphalt/blob/main/docs/CONCEPTO-Y-REQUISITOS.md
- BTA, investigación de motores y recursos: https://github.com/castrorios98/Beyond-the-Asphalt/blob/main/docs/INVESTIGACION-MOTORES-Y-RECURSOS-BTA001.md
- BTA-007, mundo abierto y GPS: https://github.com/castrorios98/Beyond-the-Asphalt/blob/main/docs/BTA-007-ENCARGO-MUNDO-ABIERTO-GPS.md
