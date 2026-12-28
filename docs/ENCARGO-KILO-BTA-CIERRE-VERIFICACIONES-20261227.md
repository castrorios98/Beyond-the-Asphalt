# Encargo a Kilo: cierre independiente de verificaciones BTA antes del piloto

Fecha: 27 de diciembre de 2026
Proyecto: Beyond the Asphalt (BTA)
Alcance prioritario: BTA-007, mundo abierto, conducción y GPS.

## Objetivo

Cerrar las verificaciones documentales y técnicas pendientes antes de autorizar cualquier piloto físico. No repetir la investigación general de motores, Sculta o Three.js ya documentada. No modificar el juego ni instalar herramientas.

## Contexto y estado que debes preservar

BTA-007 reportó:
- Corrección de un límite lateral artificial que reubicaba el vehículo aunque conservara contacto con el suelo.
- Recorrido conducido en PC hacia costa, taller y estación; encargo, cobro único, repostaje y reapertura del juego.
- Estado reportado tras reabrir: saldo $1398 y cero recuperaciones injustificadas.
- 354 regresiones, 24 pruebas de historia/economía, 17 de recorrido y 12 de GPS reportadas por el autor.
- Mediciones p95/p99 en PC; no equivalen a FPS ni rendimiento físico Android.
- APK 0.0.7 de 27.553.784 bytes con SHA-256 reportado y compatibilidad de paquete/firmante con versiones previas según el informe.
- Actualización física y pruebas en Motorola Edge 50 Pro y Lenovo Idea Tab pendientes.
- Campaña completa y streaming del mundo pendientes. El icono nuevo no está aprobado; conservar el anterior y no reabrir ese frente.

El estudio Sculta/Three.js ya está documentado: Sculta para geometría, Three.js para prototipos/intercambio GLB y Godot 4.8 como motor de ejecución Android. No asumir que integrar estas herramientas mejora el juego ni repetir una investigación genérica.

## Trabajo solicitado

1. Inspecciona la rama/commit exactos de BTA-007 y el estado de main. Determina si el código y el APK de la entrega están disponibles en el repositorio o solo en una carpeta local reportada. No inventes artefactos ni declares que has inspeccionado archivos que no tienes.
2. Audita el cambio que corrigió la reubicación artificial del vehículo. Sigue el flujo de colisiones, contacto con terreno, límites del mundo, detección de atasco y recuperación. Verifica que la recuperación solo ocurra ante atasco/salida real y que no impida explorar costa, terreno transitable o zonas fuera del asfalto.
3. Revisa el GPS propio contra el documento GPS-Y-NAVEGACION-BTA.md: grafo de vías, conexiones, entradas, alturas, sentidos, rutas, recálculo, minimapa, destino y llegadas falsas. Identifica pruebas existentes y huecos. No usar recursos ni dependencias de GTA.
4. Audita persistencia y economía del recorrido: taller, encargo, pago único, estación, repostaje, garaje/refugio, guardado, cierre y reapertura; saldo, combustible, compras, duplicación de efectos, perfiles antiguos y recuperación. Separa pruebas automatizadas, recorrido PC reportado y prueba física aún no realizada.
5. Inspecciona la integridad del APK 0.0.7: paquete, versión, arquitectura, tamaño, firma/firmante, compatibilidad de actualización con 0.0.5/0.0.6 y SHA-256. Si el APK no está disponible, deja cada punto como no verificado y solicita el artefacto; no reconstruyas ni firmes otro APK.
6. Cierra las verificaciones de la ruta Sculta → GLB → Godot 4.8 sin instalar software:
   - licencia de Sculta y dependencias transitivas, obligaciones de distribución y avisos;
   - licencia de Three.js y cualquier dependencia usada;
   - formato GLB exportado, materiales, texturas, escala, orientación, colisiones y límites;
   - compatibilidad de importación con la versión Godot 4.8 realmente usada;
   - riesgos de tamaño, memoria, draw calls, streaming y compatibilidad Android.
   No asumas que el GLB de prueba ya existe. Si no hay artefacto, define exactamente cuál falta y cómo se comprobaría.
7. Define una línea base de rendimiento antes de añadir visuales o streaming. Propón mediciones y umbrales verificables para Motorola Edge 50 Pro y Lenovo Idea Tab: FPS sostenidos y percentiles, frame time p95/p99, RAM pico, temperatura/thermal throttling, consumo, tiempos de carga, tirones, tamaño APK y estabilidad. Justifica los umbrales; no impongas 30 FPS como dato ya alcanzado ni inventes resultados.
8. Prepara un protocolo de ensayo físico separado para cada dispositivo, incluyendo versión Android, resolución/refresco, modo de energía, temperatura inicial, escena/ruta idéntica, duración, captura de métricas, fallos, recuperación, GPS, conducción fuera de asfalto, taller/estación, guardado/reapertura y criterio de suspensión por temperatura o inestabilidad. No ejecutes el piloto ni instales el APK.
9. Prioriza los bloqueos que impiden autorizar el piloto. Distingue requisitos previos de aspectos que pueden esperar (campaña completa, streaming del mundo, visuales nuevos e icono). El primer objetivo es demostrar conducción, mundo abierto, GPS, persistencia y rendimiento base.

## Restricciones obligatorias

- No modificar código, recursos, escenas, configuración ni contenido del juego.
- No compilar, reconstruir, firmar, instalar, actualizar ni desinstalar APK.
- No instalar Godot, Sculta, Blender, SDK, dependencias ni herramientas.
- No conectar ni probar teléfonos/tablets físicos; preparar el protocolo únicamente.
- No comprar, descargar, generar gastos, publicar, hacer push, merge, release ni despliegue.
- No cambiar iconos ni proponer otra ronda de diseños: las opciones anteriores fueron rechazadas y el icono actual se conserva hasta aprobación.
- No ampliar alcance a campaña completa, streaming o nuevos visuales antes de cerrar el núcleo de conducción/GPS.

## Entregables

En una carpeta estable de entrega, no en Descargas:
- INFORME-INDEPENDIENTE-BTA-007.md
- MATRIZ-EVIDENCIAS-BTA.md
- AUDITORIA-APK-Y-LICENCIAS.md
- LINEA-BASE-Y-UMBRALES.md
- PROTOCOLO-MOTOROLA-EDGE-50-PRO.md
- PROTOCOLO-LENOVO-IDEA-TAB.md
- BLOQUEOS-PARA-PILOTO.md
- SHA256SUMS para todos los archivos entregados.

Incluye base/commit, inventario de artefactos, archivos y líneas inspeccionados, hashes, comandos ejecutados y resultados reales. Clasifica cada punto como verificado por inspección, verificado por prueba local ejecutada, reportado por autor, no demostrado o bloqueado por autorización. No incluyas datos personales ni secretos.

## Criterio de cierre

La tarea se considera completa cuando los riesgos de mundo abierto/conducción/GPS, persistencia, integridad del APK, licencias/GLB y rendimiento están clasificados con evidencia; los dos protocolos físicos y los umbrales están definidos; y existe una lista concreta de bloqueos para que el responsable decida si autoriza el piloto. No declarar GO de piloto ni de lanzamiento.
