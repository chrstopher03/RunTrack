RUNTRACK SOMOTO — PLATAFORMA DEPORTIVA
=====================================

CONTENIDO
- index.html: aplicación deportiva (perfil, entrenamientos, rutas, mapas, objetivos, analítica, récords y cuenta).
- geodata-somoto.json: catálogo local de barrios, comunidades, calles y puntos de interés.
- manifest.json / icon.svg: instalación como aplicación web progresiva (PWA).
- sw.js: caché de archivos principales para carga básica sin conexión.

INICIO
1. Extrae todos los archivos en la misma carpeta.
2. Publica la carpeta en un hosting HTTPS (por ejemplo, Netlify, Vercel o GitHub Pages) o ejecuta un servidor local como Live Server.
3. Abre index.html desde esa dirección. No uses file:// para GPS ni instalación PWA.
4. Autoriza la ubicación del dispositivo para registrar recorridos. El GPS puede consumir batería y la precisión depende del teléfono y del entorno.

FUNCIONES
- Perfil deportivo: nombre, deporte principal, nivel, datos opcionales y motivación.
- Seguimiento GPS de carrera, caminata y ciclismo; cronómetro, distancia, ritmo/velocidad y calorías estimadas.
- Planificador de rutas, trazado manual, mapa de Somoto, búsqueda geográfica y rutas guardadas.
- NUEVO: constructor de rutas tocando el mapa. Selecciona salida, añade tantas paradas como quieras, marca destino y pulsa TRAZAR MI RUTA. Puedes deshacer puntos, limpiar la selección y guardar el recorrido. Las rutas seleccionadas se vuelven a abrir desde Mis rutas guardadas.
- Objetivos semanales, mensuales y anuales con progreso.
- Estadísticas: volumen por semana y deporte, tiempo total, ritmo medio aproximado y racha de actividad.
- Récords personales derivados de los entrenamientos guardados.
- Historial exportable y modo local-first.
- Cuenta y sincronización en la nube opcional con Supabase Auth + tabla protegida por RLS.

CONFIGURAR SINCRONIZACIÓN ENTRE DISPOSITIVOS (SUPABASE)
La sincronización real necesita un proyecto propio de Supabase. No se incluye una cuenta ni credenciales de servidor en este paquete.

1. Crea un proyecto en https://supabase.com/.
2. En el SQL Editor de Supabase ejecuta una vez este SQL:

create table if not exists public.runtrack_data (
  user_id uuid primary key references auth.users(id) on delete cascade,
  payload jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);
alter table public.runtrack_data enable row level security;
create policy "read own data" on public.runtrack_data for select to authenticated using (auth.uid() = user_id);
create policy "insert own data" on public.runtrack_data for insert to authenticated with check (auth.uid() = user_id);
create policy "update own data" on public.runtrack_data for update to authenticated using (auth.uid() = user_id) with check (auth.uid() = user_id);

3. En Project Settings / API copia Project URL y la clave pública (anon o publishable).
4. En RunTrack, abre Cuenta y sincronización, pega esos dos valores y pulsa GUARDAR CONFIGURACIÓN.
5. Registra una cuenta con correo y contraseña. Si Supabase exige confirmar correo, confirma el mensaje y luego inicia sesión.
6. En cada dispositivo abre la misma dirección HTTPS, introduce la misma configuración y entra con la misma cuenta.
7. Usa SINCRONIZAR AHORA. En un dispositivo nuevo, acepta cargar la copia remota cuando se pregunte.

SEGURIDAD Y PRIVACIDAD
- Usa únicamente la clave pública anon/publishable. Nunca pegues la service_role o una clave secreta en el navegador.
- Mantén habilitadas las políticas RLS. Las políticas de este esquema limitan cada fila a su propietario autenticado.
- La app guarda perfil, rutas y entrenamientos en localStorage del navegador. La sincronización sube esos datos a tu proyecto Supabase.
- La sincronización es manual o se activa después de ciertos cambios cuando ya hay una sesión iniciada; antes de cambiar de dispositivo, pulsa SINCRONIZAR AHORA y espera la confirmación.
- Los datos de salud opcionales (peso/altura) no son necesarios para usar la app. Puedes dejarlos vacíos.

LIMITACIONES IMPORTANTES
- La app no es una red social ni ofrece clasificación pública, seguimiento en vivo de otros atletas o entrenador médico.
- Los mapas usan OpenStreetMap; la búsqueda usa Nominatim y las rutas usan OSRM público. Estos servicios tienen disponibilidad y políticas propias.
- El servicio OSRM usado para el trazado calcula rutas con perfil de automóvil. Las duraciones para correr/caminar/bicicleta son aproximaciones y no navegación peatonal/ciclista garantizada.
- Calorías, ritmo, velocidad y rachas son estimaciones calculadas con los datos disponibles; no sustituyen un dispositivo deportivo certificado.
- Los mapas, la geocodificación, el servicio de rutas, el registro GPS y Supabase necesitan conexión según la función. La PWA conserva los archivos base, no descarga toda la cartografía.
- La base geográfica de Somoto es un catálogo de referencia; no constituye cartografía catastral ni garantiza que cada calle o punto tenga coordenadas verificadas.

USAR EL CONSTRUCTOR DE RUTAS CON EL MAPA\n1. En la sección Mapa de Somoto pulsa ELEGIR SALIDA y toca el mapa donde quieres comenzar.\n2. (Opcional) Pulsa AÑADIR PARADA y toca uno o varios puntos intermedios.\n3. Pulsa ELEGIR DESTINO y toca el lugar donde quieres terminar.\n4. Pulsa TRAZAR MI RUTA. El sistema conecta los puntos por calles disponibles con OSRM.\n5. Pulsa GUARDAR en el planificador para conservarla. Puedes verla de nuevo en Mis rutas guardadas.\n\nTambién puedes usar DIBUJAR PUNTOS para diseñar una línea libre punto por punto; esa modalidad mide la distancia en línea dibujada, no busca calles.\n\nRUNTRACK SOMOTO · MADRIZ, NICARAGUA
