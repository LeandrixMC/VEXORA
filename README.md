# VEXORA

**Un launcher comunitario para VODKA, con una experiencia propia y herramientas para organizar partidas y salas privadas.**

[Descargar VEXORA para Windows](https://github.com/LeandrixMC/VEXORA/releases/latest) · [Ver versiones y cambios](https://github.com/LeandrixMC/VEXORA/releases) · [Informar un problema](https://github.com/LeandrixMC/VEXORA/issues)

> **Estado del proyecto:** VEXORA 0.4.9. Las salas permiten crear una sesión y mostrar la presencia de jugadores. La sincronización de personajes, coordenadas, vehículos y progreso dentro del juego todavía no está implementada.

## Requisitos

- Windows 10 u 11 de 64 bits.
- Una instalación propia y compatible de VODKA y del juego.
- Conexión a Internet para consultar Releases y descargar actualizaciones.
- Para conectar equipos desde redes diferentes, una ruta de red compartida, como una VPN compatible, o una configuración de red que permita el tráfico del servidor.

VEXORA no incluye VODKA, archivos del juego ni partidas guardadas. Cada jugador debe contar con sus propias copias autorizadas.

## Instalación inicial

1. Abre [Releases](https://github.com/LeandrixMC/VEXORA/releases) y descarga el archivo **VEXORA-Public-*.zip** de la versión que quieras instalar. No descargues el paquete Developer.
2. Extrae el ZIP completo en una carpeta donde tu usuario de Windows pueda escribir, por ejemplo `Documentos\VEXORA`. Conserva la estructura de carpetas del paquete.
3. Abre `VEXORA.exe`. Crea tu cuenta local de VEXORA o inicia sesión si ya configuraste una.
4. En **Configuración**, selecciona la carpeta original de VODKA que contiene `vodka.exe` y `vodka-launcher.exe`. VEXORA prepara una copia separada para el uso del servidor.
5. Para **Modo Historia**, selecciona tu launcher original de VODKA y la carpeta de partidas que usas normalmente.
6. Si vas a crear un servidor, selecciona también la carpeta del juego que VODKA usa para servidores y el tipo de consola solicitado por VEXORA.

La configuración del juego para Historia y la copia que usa el servidor se mantienen separadas. VEXORA no traslada las partidas de Historia al mundo del servidor.

## Modo Historia

En **Inicio**, el botón **Jugar** abre el juego directamente. Usa la flecha junto al botón para elegir **Jugar directamente** o **Abrir launcher de VODKA**.

VEXORA puede crear una copia de seguridad de las partidas antes de iniciar VODKA cuando detecta cambios desde la copia anterior. No borres ni muevas la carpeta de partidas mientras se está ejecutando el juego.

## Crear y conectar salas

1. Ve a **Servidores** y selecciona **Crear servidor**. VEXORA abre la aplicación independiente **VEXORA Dedicated**.
2. Configura el nombre, los cupos y el puerto. Elige una interfaz de red válida para aceptar conexiones.
3. Inicia la sala y comparte la invitación con los jugadores.
4. Los invitados abren **Servidores** en VEXORA e introducen la invitación.

Para equipos en la misma red, el anfitrión y los invitados deben poder comunicarse por la red local. Para equipos en redes distintas, hace falta una VPN compartida o una configuración de red compatible. El anfitrión debe mantener VEXORA Dedicated y el servidor ejecutándose mientras los invitados se conectan.

### Alcance actual del multijugador

VEXORA 0.4.9 ofrece salas privadas y presencia de jugadores. **No sincroniza todavía a los personajes dentro del mundo**, ni sus posiciones, animaciones, vehículos, inventarios o progreso. Crear o entrar a una sala no convierte por sí solo la partida individual en una sesión multijugador dentro del juego.

## Partidas y privacidad

- Las partidas de Historia permanecen en la ubicación original configurada para VODKA.
- El mundo del servidor se guarda dentro de la instalación de VEXORA, bajo las carpetas de datos del servidor.
- La copia privada del runtime de VODKA se mantiene separada de la instalación normal.
- Las cuentas de esta etapa son locales a cada instalación; no equivalen a un servicio de identidad en la nube.
- Los paquetes públicos no incluyen tus partidas, cuenta, token de GitHub ni otros datos personales.

## Actualizaciones

VEXORA Public comprueba las Releases de este repositorio al iniciar. Cuando encuentra una Release obligatoria más nueva, muestra **Actualizar ahora** o **Recordármelo más tarde**. Si se pospone, las funciones online permanecen bloqueadas hasta actualizar. Para instalar, VEXORA verifica el SHA-256 del paquete y después reemplaza los archivos de su propia instalación.

El actualizador está disponible desde la edición Public 0.4.9. Quienes usen una versión anterior deben instalar manualmente una versión compatible desde [Releases](https://github.com/LeandrixMC/VEXORA/releases). Las versiones posteriores compatibles se podrán detectar desde el launcher.

## Ediciones

- **Public:** edición para jugadores, disponible en Releases. No incluye herramientas internas de desarrollo.
- **Developer:** edición de desarrollo para preparar paquetes públicos, publicar documentación y probar herramientas internas. No se debe distribuir como edición para jugadores.

La publicación de una nueva versión se realiza desde Developer. Después de una configuración inicial de GitHub, la herramienta busca el ZIP Public más reciente en la carpeta configurada, determina su versión y lo publica como Release.

## Ayuda y reportes

Abre un [Issue](https://github.com/LeandrixMC/VEXORA/issues) e incluye la versión de VEXORA, tu versión de Windows, los pasos para reproducir el problema y el texto del error.

**No adjuntes contraseñas, tokens de GitHub, partidas guardadas ni archivos privados.**

**ADVERTENCIA** Este launcher sigue en desarrollo por lo que puede haber fallas y errores al momento de conectar con los servidores... puede dejar su feedback y le responderemos lo más pronto posible
