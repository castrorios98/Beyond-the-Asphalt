# BTA-005 — primera candidata Android, resultado reportado
26 diciembre de 2026, 18:36 CR. Fuente: informe de Codex compartido por Andrés; la entrega local, capturas, logs y hashes todavía no han sido objeto de verificación independiente en esta actualización.

Rama `codex/bta-005-android-y-calidad-visual`, SHA `ea078a04eb2fac93bd15e19f8cd7d67e317b0336`. Código local, sin publicación ni fusión. Se informa mejora gráfica (cupé azul y detalles de carrocería; asfalto, señales, barreras, costa, palmeras, ciudad, montaña), cámara y conducción, inicio, pausa, mapa regional, garaje y estado. Primera misión con llegada al Taller Kilómetro Cero, aviso de deuda, entrega y pago persistente. Arte todavía provisional respecto al concepto aprobado.

| Verificación reportada | Resultado |
|---|---|
| Scripts | 18/18 |
| Regresiones anteriores | 41/41 |
| Recorrido 490 m, perfiles, respaldo, combustible | Aprobados |
| Primera misión y persistencia | Aprobadas |
| Interfaz PC, tres resoluciones y export datos PCK | Aprobadas |
| APK arm64 | Pendiente |
| Android Motorola/Lenovo físicos | Pendiente |

RX 550, 1280×720 en PC, dos pasadas/renderizador: Compatibility 3,62–3,65 ms por cuadro medio, 285 MiB de RAM máxima observada; Mobile 3,73–3,74 ms, 388 MiB. Compatibility seleccionado provisionalmente. No extrapolar promedio a estabilidad, temperatura, p95/p99 ni FPS de Android. No se ha demostrado 30 FPS sostenidos en Motorola/Lenovo.

## Bloqueo de generación APK
Java 17 y Android SDK existentes según el autor. Requiere dos componentes adicionales:
- [Plantillas oficiales Godot v4.8 estable](https://github.com/godotengine/godot-builds/releases/tag/4.8-stable), `Godot_v4.8-stable_export_templates.tpz`, tamaño reportado 1,26 GB, [licencia MIT y avisos de terceros](https://godotengine.org/license/). Verificar hash oficial, extraer solo Android en copia aislada.
- [Android SDK Build-Tools 36.1.0 oficial](https://dl.google.com/android/repository/build-tools_r36.1_windows.zip), 59.366.211 bytes según catálogo reportado, [términos SDK](https://developer.android.com/studio/terms). Instalar únicamente en SDK aislado, sin tocar SDK global. Conservar avisos y licencias. Comprobar almacenamiento antes; no utilizar gastos o servicios de pago.
Ambas autorizaciones están pendientes al momento de recepción del informe. No se ha descargado ni instalado por esta entrega. No instalar en teléfono/tablet ni declarar APK hasta compilar y verificar. Una vez superado, prueba física y luego mejora progresiva de fidelidad, sin comprometer rendimiento.

## Decisiones más recientes
Mantener el concepto visual original, historia propuesta por capítulos, [economía en dólares ficticios](ECONOMIA-Y-PROGRESION-BTA.md), cero compras reales o pay-to-win, [refugios/propiedades y guardado](REFUGIOS-PROPIEDADES-Y-GUARDADO.md). No dar por implementados estos diseños recientes sin pruebas. Prioridad Android, producto PC definitivo después.
## Autorización — 18:41 CR
Andrés respondió afirmativamente a la recomendación de ambas descargas oficiales. Encargo de continuación para Codex: exclusivamente plantillas Godot 4.8 y Android Build-Tools 36.1.0, verificar hashes/licencias y espacio, extraer en entornos aislados, generar y verificar APK arm64 BTA-005, entregar instrucciones. Sin gastos, publicación, fusión, cambios SDK global ni instalación en dispositivos. Autorización no equivale a descarga, compilación ni prueba ejecutada.

## Actualización 18:50 CR (reportada por Codex)
Build-Tools 36.1.0 extraídos y funcionando; autor informa hash coincidente con catálogo de Google y 11.156 archivos del SDK global sin modificación. Plantillas export Android siguen pendientes. Nuevo requisito descubierto por exportación real: [Android Platform 36 revisión 02](https://dl.google.com/android/repository/platform-36_r02.zip), 65,88 MB reportados, sujeto a autorización adicional de Andrés. El autor informa que el acceso por navegador quedó bloqueado por revisión automática tras una interrupción; no sortear ese bloqueo. Se recomienda continuar solo por permisos normales, misma copia aislada, verificación de integridad y cero gastos. APK y pruebas físicas siguen pendientes; esta actualización no otorga aprobación nueva por sí sola ni confirma hashes de primera mano.
