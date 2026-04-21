# Claude Memory

Segunda cerebro del desarrollador. Memoria persistente entre sesiones para todos los proyectos.

## Proyectos activos

### Ferdy Coach
Web de coaching de desamor.
Stack: Next.js (App Router) + Stripe + Resend + .md como DB.
Servidor: Ubuntu VPS, PM2, Nginx.
- Producción: ferdycoachdesamor.com (puerto 3000, PM2: ferdy-web)
- Test: test.ferdycoachdesamor.com (puerto 3001, PM2: ferdy-test)
- Email: ferdy.jsierra@ferdycoachdesamor.com (Resend configurado)
- Contexto: Context/ferdy-coach/

## Estructura
- Decisions/ → decisiones técnicas tomadas por proyecto
- Patterns/  → patrones reutilizables entre proyectos
- Mistakes/  → errores a no repetir
- Context/   → contexto activo por proyecto
- Sessions/  → resumen de sesiones de trabajo
