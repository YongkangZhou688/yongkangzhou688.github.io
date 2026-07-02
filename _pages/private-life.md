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
      <a href="#{{ section.id }}" data-life-jump>{{ section.title }}</a>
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

        <div class="travel-carousel" data-travel-carousel>
          <div class="travel-carousel__viewport">
            <button class="travel-carousel__control travel-carousel__control--prev" type="button" aria-label="Previous photo" data-travel-prev>
              &#8249;
            </button>

            <div class="travel-carousel__track" data-travel-track>
              <figure class="travel-carousel__slide is-active" data-travel-slide>
                <a class="image-popup travel-carousel__image-link" href="{{ section.featured_image.image | prepend: '/images/' | prepend: base_path }}">
                  <img src="{{ section.featured_image.image | prepend: '/images/' | prepend: base_path }}" alt="{{ section.featured_image.alt }}">
                </a>
              </figure>

              {% for image in section.gallery %}
                <figure class="travel-carousel__slide" data-travel-slide>
                  <a class="image-popup travel-carousel__image-link" href="{{ image.image | prepend: '/images/' | prepend: base_path }}">
                    <img src="{{ image.image | prepend: '/images/' | prepend: base_path }}" alt="{{ image.alt }}" loading="lazy" decoding="async">
                  </a>
                </figure>
              {% endfor %}
            </div>

            <button class="travel-carousel__control travel-carousel__control--next" type="button" aria-label="Next photo" data-travel-next>
              &#8250;
            </button>
          </div>

          <div class="travel-carousel__thumbs" data-travel-thumbs>
            <button class="travel-carousel__thumb is-active" type="button" aria-label="Show photo 1" data-travel-thumb>
              <img src="{{ section.featured_image.image | prepend: '/images/' | prepend: base_path }}" alt="{{ section.featured_image.alt }}">
            </button>

            {% for image in section.gallery %}
              <button class="travel-carousel__thumb" type="button" aria-label="Show photo {{ forloop.index | plus: 1 }}" data-travel-thumb>
                <img src="{{ image.image | prepend: '/images/' | prepend: base_path }}" alt="{{ image.alt }}" loading="lazy" decoding="async">
              </button>
            {% endfor %}
          </div>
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

<script>
  (function () {
    if ("scrollRestoration" in history) {
      history.scrollRestoration = "manual";
    }

    const sectionIds = new Set(Array.from(document.querySelectorAll(".life-section[id]")).map((section) => section.id));
    const hashId = window.location.hash.slice(1);

    if (sectionIds.has(hashId)) {
      history.replaceState(null, "", window.location.pathname + window.location.search);
    }

    let resetToTopOnLoad = true;

    const scrollToTop = () => {
      if (!resetToTopOnLoad) {
        return;
      }

      window.scrollTo({ top: 0, left: 0, behavior: "auto" });
    };

    requestAnimationFrame(scrollToTop);
    window.addEventListener("load", () => requestAnimationFrame(scrollToTop), { once: true });
    window.addEventListener("pageshow", (event) => {
      if (event.persisted) {
        requestAnimationFrame(scrollToTop);
      }
    });

    document.querySelectorAll("[data-life-jump]").forEach((link) => {
      link.addEventListener("click", (event) => {
        const target = document.querySelector(link.getAttribute("href"));

        if (!target) {
          return;
        }

        event.preventDefault();
        resetToTopOnLoad = false;
        history.replaceState(null, "", window.location.pathname + window.location.search);
        target.scrollIntoView({ behavior: "smooth", block: "start" });
      });
    });

    const carousels = document.querySelectorAll("[data-travel-carousel]");

    carousels.forEach((carousel) => {
      const slides = Array.from(carousel.querySelectorAll("[data-travel-slide]"));
      const thumbs = Array.from(carousel.querySelectorAll("[data-travel-thumb]"));
      const prev = carousel.querySelector("[data-travel-prev]");
      const next = carousel.querySelector("[data-travel-next]");
      const thumbsTrack = carousel.querySelector("[data-travel-thumbs]");
      let current = 0;

      const render = (index, options = {}) => {
        current = (index + slides.length) % slides.length;

        slides.forEach((slide, idx) => {
          slide.classList.toggle("is-active", idx === current);
        });

        thumbs.forEach((thumb, idx) => {
          thumb.classList.toggle("is-active", idx === current);
          if (idx === current) {
            thumb.setAttribute("aria-current", "true");
            if (options.scrollThumb && thumbsTrack) {
              const left = thumb.offsetLeft - (thumbsTrack.clientWidth - thumb.offsetWidth) / 2;
              thumbsTrack.scrollTo({ left, behavior: "smooth" });
            }
          } else {
            thumb.removeAttribute("aria-current");
          }
        });
      };

      prev.addEventListener("click", () => render(current - 1, { scrollThumb: true }));
      next.addEventListener("click", () => render(current + 1, { scrollThumb: true }));

      thumbs.forEach((thumb, idx) => {
        thumb.addEventListener("click", () => render(idx, { scrollThumb: true }));
      });

      let touchStartX = null;
      const viewport = carousel.querySelector(".travel-carousel__viewport");

      viewport.addEventListener("touchstart", (event) => {
        touchStartX = event.changedTouches[0].clientX;
      }, { passive: true });

      viewport.addEventListener("touchend", (event) => {
        if (touchStartX === null) return;
        const touchEndX = event.changedTouches[0].clientX;
        const delta = touchEndX - touchStartX;

        if (Math.abs(delta) > 40) {
          render(delta < 0 ? current + 1 : current - 1, { scrollThumb: true });
        }

        touchStartX = null;
      }, { passive: true });

      render(0);
    });
  })();
</script>
