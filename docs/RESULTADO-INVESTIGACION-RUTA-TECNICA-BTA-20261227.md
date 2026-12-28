# Resultado de investigación de ruta técnica — Beyond the Asphalt
Fecha: 27 de diciembre de 2026
Estado: investigación documental reportada como entregada; sin implementación, instalación ni GO.

## Procedencia y límite de verificación
Este registro documenta el resumen de resultados comunicado por el responsable. Los dos archivos de la entrega local se encuentran, según lo informado, en:
`C:\Users\jotam\Entregas-Proyectos\investigacion-bta-ruta-tecnica-20261227\`
Se informa que SHA256SUMS fue verificado en esa carpeta. Esta sesión no ha accedido a los dos archivos locales ni ha recalculado sus hashes; por ello, el contenido siguiente es un registro del informe recibido, no una auditoría independiente de los artefactos.

## Dictamen técnico reportado
Ruta recomendada: Godot 4.8 + glTF 2.0 (`.glb`) con Blender como herramienta DCC para crear y preparar activos.

- Sculta (GPL-3.0-or-later) queda descartado del flujo de producción recomendado.
- Three.js queda descartado del flujo de producción recomendado.
- Renderer: elegir Mobile o Compatibility según la capacidad real del dispositivo objetivo.
- Mundo abierto: streaming/carga por sectores, evitando cargar el mundo completo de una vez.
- Se preparó un plan de trabajo por hitos.

## Bloqueos y trabajo pendiente
1. El APK 0.0.7 no está disponible en el material revisado por la investigación.
2. No existe todavía un activo GLB de producción para validar el flujo completo.
3. Godot 4.8 no está instalado en el entorno de trabajo, según el informe.
4. El rendimiento en hardware físico no se ha medido.
5. La ruta recomendada aún necesita una prueba vertical: Blender → exportación GLB → importación Godot → ejecución en Android → medición en Motorola Edge 50 Pro y Lenovo Idea Tab, si se autoriza.

## Próximo paso propuesto
Preparar una prueba vertical acotada de importación GLB y streaming por sectores, con escena pequeña representativa, perfiles Mobile/Compatibility y métricas de memoria, FPS, tiempos de carga y estabilidad. No iniciar instalación, generación de activos, compilación APK ni pruebas físicas sin autorización expresa.

## Estado de autorización
- Investigación documental: reportada como entregada.
- Implementación de código: no realizada ni autorizada por este registro.
- Instalación de Godot/herramientas: no realizada ni autorizada.
- Pruebas físicas/rendimiento: no realizadas.
- GO de producción o piloto: no declarado.
