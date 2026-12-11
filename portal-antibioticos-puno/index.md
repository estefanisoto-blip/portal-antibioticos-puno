---
layout: default
title: Inicio
---

# Uso Racional de Antibióticos en la Comunidad — Puno

Bienvenido al portal informativo de orientación farmacéutica comunitaria. Nuestro objetivo es promover el consumo responsable de medicamentos y prevenir la resistencia antimicrobiana en nuestra región.

## Recomendaciones Clave

1. **No te automediques:** Los antibióticos solo combaten infecciones bacterianas, no resfriados ni gripes virales.
2. **Respeta la receta médica:** Acude a un establecimiento de salud autorizado antes de iniciar cualquier tratamiento.
3. **Completa todo el esquema:** No suspendas el antibiótico aunque te sientas mejor antes de terminar los días indicados.
4. **Conservación adecuada:** Guarda los medicamentos en un lugar fresco, seco y fuera del alcance de los niños.

## Puntos de Orientación en Puno

{% for centro in site.data.centros_salud %}
- **{{ centro.nombre }}** ({{ centro.zona }}) — Horario: {{ centro.horario }}
{% endfor %}
## Alertas Rápidas para la Población

{% for alerta in site.data.alertas %}
- **{{ alerta.titulo }}:** {{ alerta.detalle }}
{% endfor %}