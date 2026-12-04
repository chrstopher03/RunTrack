RUNTRACK SOMOTO — MADRIZ, NICARAGUA
===================================

CONTENIDO
- index.html: aplicación principal.
- manifest.json: configuración instalable PWA.
- sw.js: caché básica para abrir la aplicación.
- icon.svg: icono.

CÓMO PROBAR
1. Extrae el ZIP en una carpeta.
2. Abre la carpeta con VS Code y usa Live Server, o publica los archivos en un hosting HTTPS.
3. Abre index.html desde localhost/HTTPS.
4. Permite el acceso a la ubicación cuando el navegador lo solicite.

MAPA Y DIRECCIONES
- El mapa inicia en Somoto, Madriz.
- La vista y la búsqueda están limitadas a un área geográfica alrededor de Somoto.
- Las búsquedas usan Nominatim/OpenStreetMap y se filtran para aceptar resultados identificados dentro de Somoto/Madriz.
- El cálculo de caminos usa OSRM público con perfil de automóvil. Los tiempos para correr/caminar/bicicleta son aproximaciones, no navegación peatonal o ciclista giro a giro.
- El mapa, geocodificación, rutas y GPS necesitan internet y/o HTTPS. El GPS puede no funcionar al abrir el archivo directamente.

DATOS Y PRIVACIDAD
- Las rutas, entrenamientos y metas se guardan en localStorage del navegador y dispositivo.
- No existe cuenta, servidor propio ni sincronización entre dispositivos.
- Borrar datos del navegador puede eliminar los registros locales. Usa Exportar para conservar copias JSON.
- Los servicios de mapas son externos y tienen sus propias políticas y límites de uso.

ÁREA GEOGRÁFICA
El mapa se centra en Somoto (aprox. 13.48159, -86.59091) y usa un rectángulo de trabajo aproximado para impedir búsquedas y trazados fuera de la zona urbana configurada. No representa un límite administrativo oficial del municipio.
