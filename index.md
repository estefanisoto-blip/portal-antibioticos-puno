---
layout: default
title: Inicio
---

<section class="hero-banner" style="background-image: url('{{ '/assets/images/hero-puno.svg' | relative_url }}');">
  <div class="hero-inner">
    <h1>Uso Racional de Antibióticos en la Comunidad — Puno</h1>
    <p class="hero-lead">Portal informativo para familias y estudiantes de Puno contra la resistencia bacteriana</p>
    <div class="hero-btn-group">
      <button type="button" class="hero-btn" onclick="abrirModalGuia()">Guía Rápida</button>
      <a class="hero-btn" href="#centros-salud">Centros en Puno</a>
      <a class="hero-btn" href="{{ '/guias/' | relative_url }}">Preguntas Frecuentes</a>
    </div>
  </div>
</section>

<div id="aviso-consentimiento" class="notice-banner">
  <div class="notice-inner">
    <p>Este portal informativo es publicado mediante GitHub Pages para fomentar el uso responsable de antibióticos en Puno. Al continuar navegando aceptas este aviso educativo.</p>
    <button type="button" class="btn-amber" onclick="aceptarConsentimientoPortal()">Aceptar</button>
  </div>
</div>

<main class="page-content">
  <section id="recomendaciones" class="info-card card-with-media">
    <img src="{{ '/assets/images/card-antibiotico.svg' | relative_url }}" alt="Uso responsable" class="card-thumb">
    <div class="card-body-flex">
      <h2>Recomendaciones Clave</h2>
      <p>Portal informativo orientado a familias y estudiantes de <strong>Puno</strong> para prevenir la resistencia a los antibióticos y fomentar la consulta médica responsable.</p>
      <ol class="ordered-list">
        <li><strong>No te automediques:</strong> Los antibióticos solo combaten infecciones bacterianas, no resfriados ni gripes virales.</li>
        <li><strong>Respeta la receta médica:</strong> Acude a un establecimiento de salud autorizado antes de iniciar cualquier tratamiento.</li>
        <li><strong>Completa todo el esquema:</strong> No suspendas el antibiótico aunque te sientas mejor antes de terminar los días indicados.</li>
        <li><strong>Conservación adecuada:</strong> Guarda los medicamentos en un lugar fresco, seco y fuera del alcance de los niños.</li>
      </ol>
      <div class="card-buttons">
        <button type="button" class="btn-teal" onclick="abrirModalGuia()">Ver Reglas de Oro</button>
        <a class="btn-teal-outline" href="{{ '/guias/' | relative_url }}">Leer Guías Completas</a>
      </div>
    </div>
  </section>

  <section id="centros-salud" class="info-card card-with-media">
    <img src="{{ '/assets/images/card-hospital.svg' | relative_url }}" alt="Establecimientos en Puno" class="card-thumb">
    <div class="card-body-flex">
      <h2>Puntos de Orientación en Puno</h2>
      <div class="filter-bar">
        <button type="button" class="chip-btn" onclick="filtrarCentrosSalud('')">Todos</button>
        <button type="button" class="chip-btn" onclick="filtrarCentrosSalud('Huáscar')">Huáscar</button>
        <button type="button" class="chip-btn" onclick="filtrarCentrosSalud('Hospital')">Hospital</button>
        <button type="button" class="chip-btn" onclick="filtrarCentrosSalud('Metropolitano')">Metropolitano</button>
      </div>
      <ul id="lista-centros-salud" class="bullet-list">
        {% for centro in site.data.centros_salud %}
        <li><strong>{{ centro.nombre }}</strong> ({{ centro.zona }}) — Horario: {{ centro.horario }}</li>
        {% endfor %}
      </ul>
    </div>
  </section>

  <section id="alertas" class="info-card">
    <h2>Alertas Rápidas para la Población</h2>
    <ul class="bullet-list">
      {% for alerta in site.data.alertas %}
      <li><strong>{{ alerta.titulo }}:</strong> {{ alerta.detalle }}</li>
      {% endfor %}
    </ul>
  </section>
</main>
