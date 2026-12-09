# WFM SAD 2026 v2.0 · Gestión Integral de Cuadrantes, GIS y HHCRSP

Aplicación web 100 % autocontenida (sin servidor ni dependencias externas npm) para la coordinación de **Servicios de Ayuda a Domicilio (SAD)** con **12 profesionales + Agenda del Coordinador/a**, diseñada tomando como referencia las mejores capacidades de **Gesad**, **ecoSoftWEB**, **Mayorum/Turnozo** y motores **HHCRSP**.

## Funcionalidades principales
- **Cronograma Gantt Interactivo (Diario y Semanal L–D):** Doble vista (Equipo + Mi Agenda / Usuarios PIA), Drag & Drop inteligente con recorte automático de retén, cálculo real de desplazamientos, copia de rotaciones entre días y bloqueo clínico de usuarios **🔒 Inamovibles**.
- **Auditoría Legal en Vivo (Convenio 2026):** Control de tope diario (9 h), descanso entre jornadas (>= 12 h), pausa retribuida en continuadas (> 6 h), límite de horas complementarias en parciales de 5 h y sincronización de **Servicios Dobles PRL**.
- **Motor HHCRSP de Bajas Múltiples y Auto-Optimizador:** Sustituciones masivas en cascada sin colisiones, pesos configurables (continuidad/auxiliares conocidas, distancia real, bolsa y parciales), reubicación automática de servicios flexibles Nivel 5 y optimización local de clústeres.
- **Mapa GIS Interactivo (Leaflet / OpenStreetMap):** Rutas diarias numeradas por profesional con distancia y minutos a pie estimados (y plano SVG esquemático como respaldo offline), verificador en Google Maps y semáforo de continuidad en tiempo real.
- **Hoja de Ruta Móvil del Auxiliar:** Fichaje de entrada/salida, retrasos e incidencias sincronizados en tiempo real con el Gantt.
- **Liquidación Mensual PIA, Custodia de Llaves y RGPD:** Control de horas prescritas vs. ejecutadas e importe facturable, préstamo temporal de llaves desde caja fuerte, Audit Log RGPD, Deshacer/Rehacer, Importar/Exportar JSON, CSV UTF-8 BOM y borrado local RGPD.

## Uso directo y publicación en GitHub Pages
- Abre [index.html](index.html) directamente en el navegador o activa **GitHub Pages** desde la rama `main` (carpeta `/ (root)`).

## Desarrollo y verificación local (Node.js >= 22)
```bash
# Compilar versión autocontenida (dist/wfm-sad-2026.html + index.html)
node scripts/build-standalone.mjs

# Ejecutar todas las suites de pruebas (26 tests)
node --test tests/*.test.mjs

# Levantar servidor local seguro en http://127.0.0.1:4173/index.html
node scripts/serve.mjs
```
