# Cerrajería Gusty — caso de desarrollo web

Sitio comercial desarrollado para un negocio local, con Astro, TypeScript y Tailwind CSS, y publicación mediante Cloudflare Pages.

## Problema y alcance
Presentar servicios y cobertura, facilitar consultas por WhatsApp y teléfono y permitir cambios de contenido pedidos por el negocio. El producto es una landing estática; no incluye autenticación, cobros ni base de datos.

## Trabajo respaldado por el repositorio del cliente
- Componentes para servicios, presentación, galería y llamadas a la acción.
- Contenido centralizado en `src/data/site.ts`.
- Generación estática y configuración SEO.
- Incorporación de logo y fotografías del cliente.
- Iteraciones de servicios, horarios y conexión al perfil comercial de Google.
- Scripts de formato, lint, comprobación y build.

## Decisiones
Astro permite entregar HTML estático sin un servidor de aplicación. TypeScript ayuda a mantener coherencia en los datos del sitio. Los cambios de contenido se concentran en archivos identificables y el flujo Git conserva las iteraciones.

## Evidencia de entrega
El repositorio privado `gustycerrajeria-art/cerrajeria-gusty` conserva `c3348ab` (conexión al perfil de Google), `ecff825` (favicon del negocio) y `ff135ff` (SEO técnico). El dominio configurado en el proyecto es https://cerrajeriagusty.com.ar; la disponibilidad en vivo debe verificarse al presentar el caso.

## Cómo reproducir
El código del cliente se mantiene privado. Su README documenta la instalación y `pnpm verify`; este caso público no incluye activos del negocio ni promete acceso al código.

## Límites de las afirmaciones
No se atribuyen incrementos de ventas, conversión, tráfico o puntuaciones de rendimiento sin mediciones. El historial puede incluir asistencia de IA; la contribución profesional se debe explicar mediante requisitos, decisiones, validación y entrega.

## Derechos
La marca, el logo, las fotografías y otros recursos del negocio no se ofrecen como activos de libre reutilización. Para el portfolio personal, preferir este caso de estudio y enlaces al sitio sobre copiar los recursos a un nuevo repositorio.
