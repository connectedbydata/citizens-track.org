---
layout: event
title: "CTAI at the Internet Governance Forum, Nairobi"
date: 2026-12-14 09:00:00 +00:00
time: "09:00 - 17:00"
author: "Tim Davies"
author_url: "https://www.diplomacy.edu/people/mathilde-boddaert/"
location: "Kenyatta International Convention Centre, Nairobi, Kenya"
registration_link: 
writeup: true
excerpt: "The Citizens Track on AI and PAVE Case Book will have an exhibition space at the 2026 Internet Governance Forum in Nairobi, Kenya."
---

![Internet Governance Forum 2026](/assets/posts/igf-2026.png)

The  Citizens’ Track on AI team were at the Internet Governance Forum in Nairobi, Kenya from 14th - 18th December, hosting a stand in the exhibition area, and talking to delegates about our work and the community assembly approach. 

You can [read more about some of the activities at the stand in this post from Susan Oman on the Let's Talk AI website](https://www.letstalkai.org.uk/in-nairobi/).

Thank you to everyone who came to talk to the team, and to the volunteers who stepped in to help us on the stand throughout the week. 

## Gallery

<div class="post-gallery">
  <button type="button" class="gallery-thumb" data-full="{{ '/assets/events/igf-26-5.webp' | relative_url }}" data-caption="Delegates exploring AI literacy toolkits at the Citizens' Track stand">
    <img src="{{ '/assets/events/thumbs/igf-26-5.jpg' | relative_url }}" alt="Delegates exploring AI literacy toolkits at the Citizens' Track stand" loading="lazy">
  </button>
  <button type="button" class="gallery-thumb" data-full="{{ '/assets/events/igf-26-4.webp' | relative_url }}" data-caption="At the exhibition stand beside the 'What's AI got to do with…' poster">
    <img src="{{ '/assets/events/thumbs/igf-26-4.jpg' | relative_url }}" alt="At the exhibition stand beside the 'What's AI got to do with…' poster" loading="lazy">
  </button>
  <button type="button" class="gallery-thumb" data-full="{{ '/assets/events/igf-26-1.JPG' | relative_url }}" data-caption="Conversations with IGF delegates at the Citizens' Track on AI booth">
    <img src="{{ '/assets/events/thumbs/igf-26-1.jpg' | relative_url }}" alt="Conversations with IGF delegates at the Citizens' Track on AI booth" loading="lazy">
  </button>
  <button type="button" class="gallery-thumb" data-full="{{ '/assets/events/igf-26-2.jpg' | relative_url }}" data-caption="The Citizens' Track on AI exhibition booth in Nairobi">
    <img src="{{ '/assets/events/thumbs/igf-26-2.jpg' | relative_url }}" alt="The Citizens' Track on AI exhibition booth in Nairobi" loading="lazy">
  </button>
  <button type="button" class="gallery-thumb" data-full="{{ '/assets/events/igf-26-3.jpg' | relative_url }}" data-caption="Main plenary hall at IGF 2026 Kenya">
    <img src="{{ '/assets/events/thumbs/igf-26-3.jpg' | relative_url }}" alt="Main plenary hall at IGF 2026 Kenya" loading="lazy">
  </button>
</div>

<!-- Lightbox overlay -->
<div id="gallery-lightbox" role="dialog" aria-modal="true" aria-label="Image lightbox" tabindex="-1">
  <button id="lightbox-close" aria-label="Close lightbox">&times;</button>
  <figure>
    <img id="lightbox-img" src="" alt="">
    <figcaption id="lightbox-caption"></figcaption>
  </figure>
</div>

<script>
(function() {
  var lightbox = document.getElementById('gallery-lightbox');
  var lbImg    = document.getElementById('lightbox-img');
  var lbCap    = document.getElementById('lightbox-caption');
  var lbClose  = document.getElementById('lightbox-close');

  function openLightbox(src, caption) {
    if (!lightbox || !lbImg) return;
    lbImg.src = src;
    lbImg.alt = caption || '';
    if (lbCap) lbCap.textContent = caption || '';
    lightbox.classList.add('is-open');
    document.body.style.overflow = 'hidden';
    if (lbClose) lbClose.focus();
  }

  function closeLightbox() {
    if (!lightbox || !lbImg) return;
    lightbox.classList.remove('is-open');
    document.body.style.overflow = '';
    lbImg.src = '';
  }

  document.querySelectorAll('.gallery-thumb').forEach(function(btn) {
    btn.addEventListener('click', function() {
      openLightbox(btn.dataset.full, btn.dataset.caption);
    });
  });

  if (lbClose) {
    lbClose.addEventListener('click', closeLightbox);
  }

  if (lightbox) {
    lightbox.addEventListener('click', function(e) {
      if (e.target === lightbox || (e.target && e.target.tagName === 'FIGURE')) {
        closeLightbox();
      }
    });
  }

  document.addEventListener('keydown', function(e) {
    if (e.key === 'Escape' && lightbox && lightbox.classList.contains('is-open')) {
      closeLightbox();
    }
  });
})();
</script>

