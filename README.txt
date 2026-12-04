RUNTRACK SOMOTO — MADRIZ, NICARAGUA
===================================

CONTENIDO
- index.html: aplicación principal.
- geodata-somoto.json: catálogo geográfico local de barrios, comunidades/localidades, calles y puntos de interés.
- manifest.json: configuración instalable PWA.
- sw.js: caché básica para abrir la aplicación.
- icon.svg: icono.

CÓMO PROBAR
1. Extrae el ZIP en una carpeta.
2. Abre la carpeta con VS Code y usa Live Server, o publica los archivos en un hosting HTTPS.
3. Abre index.html desde localhost/HTTPS.
4. Permite el acceso a la ubicación cuando el navegador lo solicite.

BASE GEOGRÁFICA
- Incluye los cuatro barrios que aparecen nombrados en la cartografía del Banco Central de Nicaragua: Raúl Zapata, Orlando López, Constantino Maldonado y Pedro Joaquín Chamorro.
- Incluye un catálogo de comunidades/localidades del municipio, calles conocidas de la cabecera y puntos de referencia.
- El campo "Buscar en Somoto" ofrece sugerencias del catálogo y geocodifica la selección usando Nominatim/OpenStreetMap.
- "Puntos de interés" intenta ubicar los hitos del catálogo y muestra los que tienen una coincidencia geográfica verificable.
- Los nombres del catálogo no implican que todas las calles o localidades tengan numeración domiciliaria o coordenadas disponibles.
- La extensión del mapa es un rectángulo de trabajo aproximado para el municipio, no un polígono catastral ni límite administrativo exacto. Las búsquedas se validan además por Nicaragua y por referencias a Somoto/Madriz.

MAPA Y RUTAS
- El mapa utiliza teselas de OpenStreetMap.
- La búsqueda de direcciones utiliza Nominatim y el cálculo de caminos utiliza OSRM público con perfil de automóvil.
- Los tiempos para correr/caminar/bicicleta son aproximaciones, no navegación peatonal o ciclista giro a giro.
- Mapa, geocodificación, rutas y GPS necesitan internet y/o HTTPS. El GPS puede no funcionar al abrir el archivo directamente.

DATOS Y PRIVACIDAD
- Las rutas, entrenamientos y metas se guardan en localStorage del navegador y dispositivo.
- No existe cuenta, servidor propio ni sincronización entre dispositivos.
- Borrar datos del navegador puede eliminar los registros locales. Usa Exportar para conservar copias JSON.
- Los servicios de mapas son externos y tienen sus propias políticas y límites de uso.

FUENTES DE REFERENCIA
- Banco Central de Nicaragua, Cartografía Digital y Censo de Edificaciones: Cabecera municipal de Somoto (2017), secciones de cartografía y mapa de barrios.
- OpenStreetMap y directorios cartográficos derivados para nombres de calles y localidades.
