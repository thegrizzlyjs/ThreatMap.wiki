# Web Presentation Layer
Relevant source files
- [app.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/app.py)
- [pipeline/rendu_web.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py)

## Purpose and Scope

The Web Presentation Layer of ThreatMap provides a server-rendered, zero-JavaScript user interface for exploring OSINT cyber incident data, vulnerabilities, and advisories in France. Designed with performance, security, and accessibility in mind, the presentation layer avoids client-side JavaScript frameworks entirely, relying instead on a FastAPI backend application ([app.py1-193](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/app.py#L1-L193)), a static site generator built into the pipeline ([pipeline/rendu_web.py1-195](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L1-L195)), strict Content Security Policy (CSP) headers ([app.py39-42](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/app.py#L39-L42)), Jinja2 templating ([pipeline/rendu_web.py85-92](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L85-L92)), and a token-based CSS styling architecture ([web/css/style.css](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/web/css/style.css)).

This parent page summarizes the architecture of the web presentation stack and references its detailed child pages.

[Flowchart Diagram]

Sources: `app.py:39-192`, `pipeline/rendu_web.py:85-92`

---

## 5.1 FastAPI Application and GET Filtering

For details, see [FastAPI Application and GET Filtering](/thegrizzlyjs/ThreatMap/5.1-fastapi-application-and-get-filtering).

The FastAPI application initializes routes, loads validated export artifacts into memory during its ASGI lifespan ([app.py177-185](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/app.py#L177-L185)), and handles stateless query-parameter filtering for dashboard interactions (`[app.py:134-153]`). The application enforces a strict CSP header ([app.py39-51](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/app.py#L39-L51)) that blocks external scripts and connects, adhering to the zero-JS design philosophy.

Request parameters (such as `period`, `dept`, `sector`, `group`, `status`, `sev`, and `theme`) are validated and passed through the filtering and data engines ([pipeline/filter_engine.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/filter_engine.py) and [pipeline/data_engine.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/data_engine.py)) to compute dashboard summaries dynamically.

[Flowchart Diagram]

Sources: `pipeline/rendu_web.py:1-37`, `pipeline/rendu_web.py:144-167`

---

## 5.2 Static Site Rendering and SVG Map

For details, see [Static Site Rendering and SVG Map](/thegrizzlyjs/ThreatMap/5.2-static-site-rendering-and-svg-map).

In addition to serving live requests via FastAPI, the pipeline includes static site generation capabilities ([pipeline/rendu_web.py1-37](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L1-L37)). Functions such as `_projeter()` transform geographical coordinates into SVG choropleth map coordinates for metropolitan France and overseas territories ([pipeline/rendu_web.py144-167](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L144-L167)). The rendering engine aggregates department counts ([pipeline/rendu_web.py178-186](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L178-L186)), builds department summaries ([pipeline/rendu_web.py189-195](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L189-L195)), and copies required static assets.

---

## 5.3 Jinja2 Templates and Components

For details, see [Jinja2 Templates and Components](/thegrizzlyjs/ThreatMap/5.3-jinja2-templates-and-components).

Templates are managed using Jinja2 with auto-escaping enabled by default ([pipeline/rendu_web.py85-92](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L85-L92)). The template hierarchy includes layout shells (`base`, `entete`, `navigation`, `pied_de_page`) and page-specific templates like `accueil.html.j2`, `evenements.html.j2`, and `incident.html.j2` ([app.py173-175](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/app.py#L173-L175)). Reusable components—such as KPI headers, timeline feeds, filter forms, and share links—structure the user interface, alongside static legal and informational pages (`[pipeline/rendu_web.py:31-36]`).

---

## 5.4 Styling, Theming and Accessibility

For details, see [Styling, Theming and Accessibility](/thegrizzlyjs/ThreatMap/5.4-styling-theming-and-accessibility).

The styling layer relies on [web/css/style.css](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/web/css/style.css) (referenced in [pipeline/rendu_web.py32](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L32-L32) and [app.py37](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/app.py#L37-L37)), which implements a design token system, Security Operations Center (SOC) grid layouts, and HUD drawers. It incorporates threat and severity color tokens (e.g., `COULEURS_STATUT` defined in [pipeline/rendu_web.py38-43](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L38-L43)), dark and light theme switching, responsive design rules, print-friendly styles, and WCAG accessibility considerations.