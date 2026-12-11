---
layout: default
title: Inicio
---

<section class="hero-oneflow" style="background-image: url('{{ '/assets/images/hero-puno.svg' | relative_url }}');">
  <div class="hero-overlay">
    <div class="hero-content">
      <h1>Uso Racional de Antibióticos en Puno</h1>
      <p class="hero-subtitle">Portal comunitario de orientación farmacéutica y prevención de resistencia antimicrobiana</p>
      <div class="hero-actions">
        <a class="btn-outline-light" href="#recomendaciones">Ver Recomendaciones</a>
        <a class="btn-outline-light" href="#centros-salud">Centros de Salud</a>
        <a class="btn-outline-light" href="{{ '/guias/' | relative_url }}">Guías Rápidas</a>
      </div>
    </div>
  </div>
</section>

<div id="cookie-aviso-banner" class="cookie-banner-terracotta">
  <div class="cookie-inner">
    <p>
      Este sitio web estático es publicado mediante GitHub Pages con fines educativos y de orientación comunitaria sobre el uso responsable de antibióticos en Puno. Al continuar navegando aceptas el uso básico de almacenamiento local para recordar este aviso.
    </p>
    <p class="cookie-sub">
      Revisa las secciones de <a href="{{ '/guias/' | relative_url }}">Guías Rápidas</a> y <a href="{{ '/about/' | relative_url }}">Acerca del Proyecto</a> para conocer más detalles.
    </p>
    <button type="button" class="btn-agree-amber" onclick="aceptarAvisoCookies()">Aceptar</button>
  </div>
</div>

<main class="main-sections">
  <section id="recomendaciones" class="content-card">
    <h2>Recomendaciones Clave</h2>
    <p class="section-intro">Portal informativo orientado a familias y estudiantes de <strong>Puno</strong> para prevenir la resistencia a los antibióticos y fomentar la consulta médica responsable.</p>
    <ol class="styled-list">
      <li><strong>No te automediques:</strong> Los antibióticos solo combaten infecciones bacterianas, no resfriados ni gripes virales.</li>
      <li><strong>Respeta la receta médica:</strong> Acude a un establecimiento de salud autorizado antes de iniciar cualquier tratamiento.</li>
      <li><strong>Completa todo el esquema:</strong> No suspendas el antibiótico aunque te sientas mejor antes de terminar los días indicados.</li>
      <li><strong>Conservación adecuada:</strong> Guarda los medicamentos en un lugar fresco, seco y fuera del alcance de los niños.</li>
    </ol>
    <div class="card-cta-row">
      <a class="btn-primary-teal" href="{{ '/guias/' | relative_url }}">Consultar Preguntas Frecuentes</a>
    </div>
  </section>

  <section id="centros-salud" class="content-card">
    <h2>Puntos de Orientación en Puno</h2>
    <ul class="styled-list">
      {% for centro in site.data.centros_salud %}
      <li><strong>{{ centro.nombre }}</strong> ({{ centro.zona }}) — Horario: {{ centro.horario }}</li>
      {% endfor %}
    </ul>
  </section>

  <section id="alertas" class="content-card">
    <h2>Alertas Rápidas para la Población</h2>
    <ul class="styled-list">
      {% for alerta in site.data.alertas %}
      <li><strong>{{ alerta.titulo }}:</strong> {{ alerta.detalle }}</li>
      {% endfor %}
    </ul>
  </section>
</main>