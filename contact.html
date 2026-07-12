// Scroll-reveal for elements marked with .reveal
document.addEventListener('DOMContentLoaded', () => {
  const revealEls = document.querySelectorAll('.reveal');
  if ('IntersectionObserver' in window) {
    const io = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
          io.unobserve(entry.target);
        }
      });
    }, { threshold: 0.15, rootMargin: '0px 0px -40px 0px' });
    revealEls.forEach((el, i) => {
      el.style.transitionDelay = `${Math.min(i % 4, 3) * 90}ms`;
      io.observe(el);
    });
  } else {
    revealEls.forEach((el) => el.classList.add('is-visible'));
  }

  // Mobile menu toggle
  const menuBtn = document.getElementById('menu-toggle');
  const menu = document.getElementById('mobile-menu');
  if (menuBtn && menu) {
    menuBtn.addEventListener('click', () => {
      const isOpen = menu.classList.toggle('open');
      menuBtn.setAttribute('aria-expanded', isOpen ? 'true' : 'false');
    });
    menu.querySelectorAll('a').forEach((link) => {
      link.addEventListener('click', () => {
        menu.classList.remove('open');
        menuBtn.setAttribute('aria-expanded', 'false');
      });
    });
  }

  // Journey accordion (journey.html)
  document.querySelectorAll('[data-journey-trigger]').forEach((trigger) => {
    trigger.addEventListener('click', () => {
      const panel = document.getElementById(trigger.getAttribute('aria-controls'));
      const expanded = trigger.getAttribute('aria-expanded') === 'true';
      trigger.setAttribute('aria-expanded', String(!expanded));
      if (panel) {
        panel.style.maxHeight = expanded ? '0px' : panel.scrollHeight + 'px';
      }
      const chevron = trigger.querySelector('[data-chevron]');
      if (chevron) chevron.style.transform = expanded ? 'rotate(0deg)' : 'rotate(180deg)';
    });
  });

  // Ring diagram labels (approach.html)
  document.querySelectorAll('[data-ring]').forEach((ring) => {
    const targetId = ring.getAttribute('data-ring');
    const label = document.getElementById(targetId);
    const activate = () => {
      document.querySelectorAll('.ring-caption').forEach((c) => c.classList.add('hidden'));
      if (label) label.classList.remove('hidden');
      document.querySelectorAll('[data-ring]').forEach((r) => r.setAttribute('aria-pressed', 'false'));
      ring.setAttribute('aria-pressed', 'true');
    };
    ring.addEventListener('click', activate);
    ring.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); activate(); }
    });
    ring.addEventListener('mouseenter', activate);
  });

  // Footer year
  const yearEl = document.getElementById('year');
  if (yearEl) yearEl.textContent = new Date().getFullYear();
});
