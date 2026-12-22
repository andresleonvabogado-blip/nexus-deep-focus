# Nexus Deep Focus 1.2.1
Aplicación portable de concentración y planificación local para Windows 10/11 x64.

[Descarga para Windows x64](https://github.com/andresleonvabogado-blip/nexus-deep-focus/releases/download/v1.2.1/Nexus-Deep-Focus-Windows-x64-1.2.1.zip) · [Código y sumas SHA-256](https://github.com/andresleonvabogado-blip/nexus-deep-focus/releases/tag/v1.2.1)

## Correcciones 1.2.1
- Si el disco rechaza el guardado, se recuperan los datos confirmados.
- Se validan las sesiones, los identificadores y las copias antes de restaurar.
- Las consultas periódicas sin cambios evitan volver a transferir el historial completo. Se actualiza el reloj una vez por segundo.
- Las pruebas en Linux incluyen arranque, tareas, pausa, recarga y finalización en Chromium. Pendiente en Windows físico. No tiene firma Authenticode.
- Cierra la versión anterior, haz una copia desde Ajustes y extrae el ZIP en una carpeta nueva.

## Uso
Extrae el ZIP completo y abre **Nexus Deep Focus.cmd**. Usa el navegador predeterminado (local: 127.0.0.1:17947). No requiere PowerShell, pip, cuenta, conexión ni administrador. Usa **Salir** para cerrar el proceso. Si no abre, ejecuta Diagnostico.cmd o consulta %LOCALAPPDATA%\NexusDeepFocus\error.log.

## Novedades 1.2
- Revisión diaria local: logros, obstáculos, siguiente paso, valoración 1–5, resumen del día y exportación TXT.
- Agenda detecta bloques que se superponen, incluso entre días. Señala advertencias sin imponer cambios. Duplicación opcional de tareas para mañana; no copia vencimientos ni tiempo ya trabajado.
- Sesiones rápidas de 25, 50 y 90 minutos. Cambian la duración de concentración guardada; no comienzan automáticamente.
- Compatibilidad con v1.0 y v1.1: migra a esquema 3 y conserva una copia previa; las versiones antiguas no leen el nuevo esquema.
- Inspiración adicional: Stretchly (https://github.com/hovancik/stretchly), recordatorios de descansos; ActivityWatch (https://github.com/ActivityWatch/activitywatch), privacidad y análisis local; Super Productivity, revisión al cierre del día. No se incluyó seguimiento automático de ventanas ni servicios de vigilancia en segundo plano.
## Funciones de 1.1 conservadas
- Agenda: tareas con fecha de trabajo, hora, vencimiento, prioridad alta/normal/baja, estimación y notas. Vistas Hoy, Próximas, Sin fecha, Todas, Listas, búsqueda y ajuste del orden. La vista Hoy incluye pendientes de días anteriores; no suma el tiempo ya trabajado a la estimación pendiente.
- Exportación ICS de los bloques pendientes que tengan fecha y hora. Importa el archivo manualmente en Google Calendar, Outlook u otro calendario. No es sincronización automática; fechas convertidas a UTC usando el huso del equipo al exportar. Exportar de nuevo e importar puede duplicar eventos según el calendario.
- Modo flujo libre: cuenta hacia arriba, con límite configurable de 15–180 min. Al terminar, propone descanso corto o largo si trabajaste al menos 60 minutos. No cuenta como ciclo Pomodoro. El modo Pomodoro conserva pausas cortas/largas y ciclos configurables.
- Historial con gráfico de 7 días, mapa de actividad de 28 días, minutos por tarea y área, opción de eliminar sesiones y exportación CSV. Las sesiones cruzando medianoche se atribuyen al día de finalización. La racha usa días con al menos 60 segundos.
- Convierte distracciones en tareas. Aviso sonoro y notificaciones del navegador bajo permiso explícito. El aviso no funciona con navegador o motor cerrados, y depende de permisos del navegador y del sistema.
- Migración automática de v1.0 a v1.1: conserva tareas, historial y temporizador. Crea state-v1-backup.json antes de la migración si no existe. La versión 1.0 no lee datos 1.1. Antes de restaurar una copia, 1.1 guarda el estado previo como pre-restauracion-*.json. Copias sin cifrado.

## Privacidad y eficiencia
Los datos viven en %LOCALAPPDATA%\NexusDeepFocus\state.json. Sin telemetría, dependencias de terceros o recursos externos. Estado protegido por token de sesión, Host/Origin y CSP. Motor en loopback, inactividad cierra el servidor tras aproximadamente 3 minutos si no llega actividad de la interfaz. La cuenta de tiempo se recupera al abrir de nuevo; no se inicia otra sesión automáticamente. El modo enfoque oculta el resto de la interfaz, no bloquea sitios ni aplicaciones. No modifica procesos ni políticas del sistema.

## Investigación de repositorios
Se estudiaron como referencia funcional, sin copiar código, recursos ni interfaz:
- Super Productivity: https://github.com/super-productivity/super-productivity — planificación del día, seguimiento de tiempo, flujo de trabajo y exportación.
- Pomatez: https://github.com/zidoro/pomatez — reglas ajustables, lista de tareas y descansos.
- FocusFlow: https://github.com/abzakir/focusflow — prioridades, fechas, filtros, diario privado y visualización.
- Pomodro: https://github.com/knuznr/pomodro — cola de tareas, estado persistente y decisiones de inicio/finalización explícitas.
Nexus se implementó con Python estándar, JavaScript y CSS, sin Electron, sin dependencias npm y sin incorporar código de estos proyectos.


El ZIP portable incluye CPython 3.12 x64 con su licencia. Para verificar las fuentes usa python tests/test_focus.py y node tests/test_ui.js.
