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

## APK generado — 19:00 CR (autor reporta)
Codex informa exportación terminada: Beyond the Asphalt 0.0.5, APK 27,5 MB, arm64, Android mínimo 7.0, objetivo SDK 36, firma de depuración v2/v3 e integridad/alineación 16 KiB aprobadas. Se informa 41/41 pruebas anteriores en PC, SDK global intacto, componentes oficiales verificados y extraídos de forma aislada. No se proporcionó en el mensaje la huella concreta del APK o de descargas; revisar la evidencia local/recibo antes de afirmar una auditoría independiente o distribuir. Icono predeterminado de Godot todavía provisional. No hubo instalación física, publicación, fusión ni gastos reportados. 

Siguiente paso: copiar APK al dispositivo con autorización del propietario, instalar manualmente la candidata, abrir en horizontal, tocar Conducir, seguir objetivo al taller y verificar misión, controles, lectura del HUD, mapa, guardado y reanudación; empezar por Lenovo y repetir en Motorola. Abrir con un perfil de prueba y conservar la posibilidad de retirar la app; no autorizar cambios globales de seguridad ni aplicaciones desconocidas fuera de la instalación puntual. Medir estabilidad, tiempos de cuadro p95/p99, FPS, RAM/temperatura y consumo en recorridos equivalentes de ambos equipos antes de certificar 30 FPS. La firma de depuración sirve para ensayo, no es una firma de distribución definitiva. Los gráficos son provisionales; no se ha demostrado todavía calidad final.

## Verificación del archivo de entrega — 19:06 CR
Se localizó la copia de entrega `BTA-005-arm64.apk` (27.499.603 bytes). SHA-256 calculado directamente: `2d918542a7f3ef76dfeb2e2d872d900b1cbfd4411575202c4d05757c1ffb99d1`, coincide con el manifiesto local Android/SHA256.txt. Esta verificación no es una auditoría del código, firma o ejecución física. Andrés recibirá primero la prueba en su Motorola. No se publicó ni instaló el APK desde esta sesión.

## Aceptación inicial en Motorola — 19:08 CR
Andrés informa «la prueba resultó bien» tras indicar que probaría en su Motorola. Es la primera aceptación física comunicada, limitada a lo que probó; no equivale a medición de 30 FPS, temperatura, evaluación de todas las funciones ni aceptación en Lenovo. Solicita sustituir el icono de Godot por un icono original de Beyond the Asphalt. El siguiente APK debe usar identidad propia en Android, icono adaptable y legible a tamaño pequeño (sin marcas de juegos o fabricantes), coherente con pantalla de inicio; presentar propuesta visual para revisión. Windows posterior debe reutilizar la marca. No cambiar identificador ni firma de la app sin valorar compatibilidad y progreso. No se han hecho cambios de código ni nuevas instalaciones en esta actualización.
