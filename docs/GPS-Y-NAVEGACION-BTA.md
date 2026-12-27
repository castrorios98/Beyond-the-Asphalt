# GPS propio de Beyond the Asphalt
26 diciembre de 2026, 21:25 CR. El propietario aprueba tomar como referencia las lecciones de GPS Vanilla Plus (GTA SA), sin reactivar proyectos GTA ni depender de su juego, datos, binarios o recursos. Diseño para Godot y mapa original; pendiente implementación.

## Qué conservar de la investigación
[Revisión GTA](https://github.com/castrorios98/gps-vanilla-plus/blob/main/docs/REVISION-20261224.md) y [BEAM-GPS-018](https://github.com/castrorios98/gps-vanilla-plus/blob/beam/gps-018/docs/BEAM-GPS-018.md) documentan lecciones sobre zonas descargadas, recorridos en contravía, marcador visible sin ruta y llegada falsa por calles cercanas o superpuestas. 9/9 del simulador según informe anterior; nunca acreditó prueba real de ese candidato, rendimiento o streaming. No trasplantar dependencias GTA, sus archivos de mapa ni código ajeno sin comprobar titularidad y licencia. Usar diseño original y reutilizar código propio portable solo si se audita y resulta apropiado.

## Arquitectura propuesta
- Grafo de carreteras original, aristas dirigidas con distancia, velocidad estimada, sentido, unión real a intersecciones, nivel/altura, accesos, tipo de vía y restricciones. No tratar puentes superpuestos como cruces conectados. Separar malla visual de navegación y AI; sectores comparten identificadores estables, el grafo ligero puede mantenerse cargado.
- Búsqueda A* (o equivalente) con coste de tiempo/distancia, objetivo marcado en mapa de pausa o misión, ajuste a segmento transitable más próximo verificando altura y dirección. Para un destino fuera de carretera, marcar entrada accesible y aclarar tramo no vial, no inventar conexión.
- Mostrar ruta coherente en mapa y minimapa; indicador del próximo giro, distancia y llegada contextual mediante mismo segmento/acceso correcto. GPS no cambia el control del vehículo. Mantener cámara y HUD aprobados, botón para cancelar destino, selección clara de estación, refugio o trabajo.
- Recalcular tras desvío real y cambios válidos con debounce y presupuesto de tiempo. No recalcular por cada fotograma, borrar ruta en un fallo temporal ni confundir marcador con ruta válida. Mostrará «recalculando» o «ruta no disponible» si procede, con marcador conservado; indicar la ruta antigua como no actualizada si quedó obsoleta. No forzar streaming de escenas para buscar.
- Compatibilidad Android primero, sin conexión a servicios de navegación externos, sin coste. Cargar y reutilizar mapa original, no copiar carreteras, íconos, nombres o archivos de GTA.

## Pruebas y etapas
1. Corpus reproducible: dos calles superpuestas, puente sin acceso directo, carril de sentido único, parque/sendero no transitable por coche, destino fuera de carretera, giro tras desviarse, sector descargado, ruta imposible, llegada falsa a calle paralela, cambio/cancelación de marcador, transición ciudad-costa-montaña.
2. Verificar continuidad de ruta y objetivos al entrar/salir de pausa, guardar/reanudar una misión, iniciar carrera y rescate. Marcadores de gasolina y refugios se resuelven al acceso transitable, no distancia euclídea. Nunca bloquear progreso si navegación falla.
3. Medición en PC y ambos dispositivos objetivos (autorizados): latencia p50/p95 de cálculo y recálculo, memoria y tiempo de cuadro; no bloquear interfaz ni degradar 30 FPS objetivo; no certificar sin prueba física.
4. Implementar primero una ruta navegable y seleccionable sobre el mapa BTA, con pruebas y capturas reales; ampliar gradualmente al mapa completo. Sin cambios en repositorios GTA ni reinstalación de GTA.

Decisión adicional: distribución directa gratuita desde repositorio/release es opción preferida por Andrés frente a tarifas de Play Store/Steam, sin autorización de publicación de esta candidata.
