---
layout: single
title: "Private Life"
permalink: /private-life/
author_profile: false
classes: private-life-page
---

{% assign life = site.data.private-life %}

<section class="private-life-hero">
  <p class="private-life-hero__eyebrow">{{ life.intro.eyebrow }}</p>
  <p class="private-life-hero__lead">{{ life.intro.lead }}</p>
  <div class="private-life-hero__body">
    {{ life.intro.body | markdownify }}
  </div>
  <div class="private-life-hero__links">
    {% for section in life.sections %}
      <a href="#{{ section.id }}">{{ section.title }}</a>
    {% endfor %}
  </div>
</section>

{% for section in life.sections %}
  <section class="life-section{% if section.layout == 'editorial_gallery' %} life-section--travel{% endif %}" id="{{ section.id }}">
    <div class="life-section__header">
      <p class="life-section__eyebrow">{{ section.eyebrow }}</p>
      <h2>{{ section.title }}</h2>
      <div class="life-section__description">
        {{ section.description | markdownify }}
      </div>
    </div>

    {% if section.layout == "editorial_gallery" %}
      <div class="travel-editorial">
        <div class="travel-editorial__intro">
          {{ section.intro_body | markdownify }}
        </div>

        <figure class="travel-featured">
          <a class="image-popup travel-featured__link" href="{{ section.featured_image.image | prepend: '/images/' | prepend: base_path }}">
            <img src="{{ section.featured_image.image | prepend: '/images/' | prepend: base_path }}" alt="{{ section.featured_image.alt }}">
          </a>
        </figure>

        <div class="travel-gallery">
          {% for image in section.gallery %}
            <figure class="travel-gallery__item">
              <a class="image-popup travel-gallery__link" href="{{ image.image | prepend: '/images/' | prepend: base_path }}">
                <img src="{{ image.image | prepend: '/images/' | prepend: base_path }}" alt="{{ image.alt }}" loading="lazy" decoding="async">
              </a>
            </figure>
          {% endfor %}
        </div>
      </div>
    {% elsif section.items and section.items.size > 0 %}
      <div class="life-grid">
        {% for item in section.items %}
          <article class="life-card">
            <div class="life-card__media{% unless item.image %} life-card__media--placeholder{% endunless %}">
              {% if item.image %}
                <img src="{{ item.image | prepend: '/images/' | prepend: base_path }}" alt="{{ item.alt | default: item.title }}">
              {% else %}
                <span>Photo coming soon</span>
              {% endif %}
            </div>
            <div class="life-card__body">
              <h3>{{ item.title }}</h3>
              {% if item.description %}
                <div class="life-card__description">
                  {{ item.description | markdownify }}
                </div>
              {% endif %}
              {% if item.meta %}
                <p class="life-card__meta">{{ item.meta }}</p>
              {% endif %}
            </div>
          </article>
        {% endfor %}
      </div>
    {% else %}
      <div class="life-empty-state">
        <p>{{ section.empty_message }}</p>
      </div>
    {% endif %}
  </section>
{% endfor %}
