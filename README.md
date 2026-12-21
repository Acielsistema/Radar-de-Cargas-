# Radar de Cargas y Radar de Empleo

Este repositorio contiene dos aplicaciones independientes:

- **Radar de Cargas:** aplicación principal en la raíz del repositorio.
- **Radar de Empleo – Comercio Exterior:** aplicación móvil independiente en [`/empleo/`](./empleo/).

## Radar de Empleo
- Página: https://acielsistema.github.io/Radar-de-Cargas-/empleo/
- Código y documentación: [carpeta empleo](./empleo/)
- Backend: Supabase, tabla `public.empleo_ofertas` y Edge Function `buscar-empleos`.

Las dos aplicaciones mantienen sus pantallas y datos separados. No reemplazar ni modificar la aplicación de Radar de Cargas al actualizar Radar de Empleo.
