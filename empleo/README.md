# Radar de Empleo - Comercio Exterior

Aplicación PWA independiente alojada en la ruta `/empleo/` del repositorio.

## Funciones implementadas
- Interfaz móvil instalable.
- Inicio de sesión con Supabase Auth (el usuario introduce su contraseña directamente en la app; nunca debe compartirla por chat).
- Búsqueda de vacantes recientes mediante una función de Supabase Edge Functions.
- Resultados guardados en la tabla `public.empleo_ofertas`, vinculados al usuario autenticado.
- Deduplicación por usuario y URL.
- Puntaje orientativo de coincidencia, estado de seguimiento y enlace a la publicación.
- Fuentes manuales de búsqueda: LinkedIn, Buscojobs, Computrabajo, Indeed, Gallito, Advice, Manpower, Smart Talent y Uruguay Concursa.
- Guardado manual de ofertas y opción de marcar una oferta como postulada.

## Backend
- Proyecto Supabase: `jqjxebjhtyjpyscuiitu` (proyecto Radar).
- Edge Function: `buscar-empleos` (JWT requerido).
- La función consulta Google Noticias RSS con términos de comercio exterior, importaciones, exportaciones, aduana y logística internacional en Uruguay, y guarda resultados que superan el filtro de relevancia.
- La tabla tiene RLS: cada usuario solo puede leer, insertar, modificar y borrar sus propias ofertas.

## Limitaciones
- La búsqueda automática actual usa Google Noticias RSS; no equivale a cobertura exhaustiva de LinkedIn, Buscojobs, Computrabajo u otros portales.
- Los resultados indexados pueden estar desactualizados o no confirmar que la vacante siga abierta. Verifica siempre la publicación original.
- No se consultan grupos privados ni páginas que requieran iniciar sesión.
- La primera búsqueda automática desde la app requiere iniciar sesión con una cuenta ya creada en Supabase Auth.

## Publicación
Ruta prevista de GitHub Pages: https://acielsistema.github.io/Radar-de-Cargas-/empleo/
La disponibilidad pública de esta URL debe comprobarse en GitHub Pages.
