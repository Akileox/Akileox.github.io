---
layout: default
permalink: /blog/
author_profile: false
classes: wide
---

<div class="blog-wrap">

  <div class="blog-header" markdown="0">
    <div>
      <h1 style="font-family:var(--font-serif);font-size:2rem;font-weight:700;color:var(--text);margin:0 0 0.5rem;letter-spacing:-0.01em;">Blog</h1>
      <p style="color:var(--text-muted);font-size:0.95rem;margin:0;">To share my ideas and experiences, and what I'm working on.</p>
    </div>
    <a href="/requests/" class="blog-request-btn" title="요청함 — 논문 분석·아이디어 요청"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg><span>요청함</span></a>
  </div>

  <!-- Category Filter -->
  <div class="blog-filter">
    <button class="blog-filter__btn active" data-filter="all">All</button>
    <button class="blog-filter__btn" data-filter="Daily">Daily</button>
    <button class="blog-filter__btn" data-filter="Idea">Idea</button>
    <button class="blog-filter__btn" data-filter="Project">Project</button>
    <button class="blog-filter__btn" data-filter="Mentoring">Mentoring</button>
    <button class="blog-filter__btn" data-filter="AI">AI</button>
  </div>

  <!-- Project 하위 분류 (_data/projects.yml) -->
  <div class="blog-subfilter" id="project-filter" hidden>
    <button class="blog-subfilter__btn active" data-project="all">All projects</button>
    {% for pr in site.data.projects %}{% assign pr_posts = site.posts | where: "project", pr.id %}{% if pr_posts.size > 0 %}
    <button class="blog-subfilter__btn" data-project="{{ pr.id }}">{{ pr.name }} <span>{{ pr_posts.size }}</span></button>
    {% endif %}{% endfor %}
  </div>

  <!-- Post List -->
  <div class="blog-list" id="blog-list">
    {% for post in site.posts %}
    <a href="{{ post.url | relative_url }}"
       class="blog-list-item"
       data-category="{{ post.categories.first }}"
       data-project="{{ post.project }}">
      {% if post.header.teaser %}
      <div class="blog-list-item__img">
        <img src="{{ post.header.teaser | relative_url }}" alt="{{ post.title }}">
      </div>
      {% endif %}
      <div class="blog-list-item__content">
        {% assign pcat = post.categories.first | downcase %}
        <span class="cat-badge cat-badge--{{ pcat }}">{{ post.categories.first | default: "Post" }}</span>{% if post.project %}{% assign pr = site.data.projects | where: "id", post.project | first %}<span class="project-badge">{{ pr.name | default: post.project }}</span>{% endif %}
        <h2 class="blog-list-item__title">{{ post.title }}</h2>
        <p class="blog-list-item__excerpt">{{ post.excerpt | strip_html | truncatewords: 30 }}</p>
        <p class="blog-list-item__meta">{{ post.date | date: "%Y. %m. %d" }}</p>
      </div>
    </a>
    {% endfor %}
  </div>

</div>

<script>
  const btns = document.querySelectorAll('.blog-filter__btn');
  const subBtns = document.querySelectorAll('.blog-subfilter__btn');
  const subBar = document.getElementById('project-filter');
  const items = document.querySelectorAll('.blog-list-item');

  function applyFilter(category, project) {
    btns.forEach(b => b.classList.toggle('active', b.dataset.filter === category));
    subBtns.forEach(b => b.classList.toggle('active', b.dataset.project === project));
    subBar.hidden = category !== 'Project';
    items.forEach(item => {
      const show = (category === 'all' || item.dataset.category === category)
        && (project === 'all' || item.dataset.project === project);
      item.style.display = show ? 'flex' : 'none';
    });
  }

  // 글의 프로젝트 배지가 /blog/#project=<id> 로 연결된다.
  function applyHash() {
    const id = (location.hash.match(/^#project=(.+)$/) || [])[1];
    if (id && [...subBtns].some(b => b.dataset.project === id)) applyFilter('Project', id);
  }

  btns.forEach(b => b.addEventListener('click', () => applyFilter(b.dataset.filter, 'all')));
  subBtns.forEach(b => b.addEventListener('click', () => applyFilter('Project', b.dataset.project)));
  window.addEventListener('hashchange', applyHash);
  applyHash();
</script>
