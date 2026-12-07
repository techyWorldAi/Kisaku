<script setup lang="ts">
const whatsappUrl = 'https://wa.me/254796819798?text=Hi%2C%20I%27d%20like%20to%20know%20more%20about%20your%20products.';
</script>

<template>
  <a
    class="whatsapp-button"
    :href="whatsappUrl"
    target="_blank"
    rel="noopener noreferrer"
    aria-label="Chat with Tshop on WhatsApp"
    title="Chat with us on WhatsApp"
  >
    <svg viewBox="0 0 32 32" aria-hidden="true" focusable="false">
      <path fill="currentColor" d="M16.02 3.2a12.63 12.63 0 0 0-10.8 19.17L3.5 28.8l6.6-1.73A12.62 12.62 0 1 0 16.02 3.2Zm0 22.98c-1.9 0-3.77-.51-5.4-1.48l-.39-.23-3.92 1.03 1.05-3.82-.25-.4a10.35 10.35 0 1 1 8.91 4.9Zm5.68-7.75c-.31-.16-1.84-.91-2.12-1.02-.28-.1-.49-.15-.7.16-.2.31-.8 1.02-.98 1.23-.18.2-.36.23-.67.08-.31-.16-1.31-.49-2.5-1.54-.92-.82-1.54-1.83-1.72-2.14-.18-.31-.02-.48.14-.63.14-.14.31-.36.46-.54.16-.18.21-.31.31-.52.1-.21.05-.39-.03-.55-.08-.15-.7-1.69-.96-2.31-.25-.6-.51-.52-.7-.53l-.6-.01c-.2 0-.54.08-.82.39-.28.31-1.08 1.05-1.08 2.56s1.11 2.97 1.26 3.18c.16.2 2.18 3.33 5.28 4.67.74.32 1.31.51 1.76.65.74.23 1.41.2 1.94.12.59-.09 1.84-.75 2.1-1.48.26-.72.26-1.33.18-1.46-.08-.13-.28-.2-.59-.36Z" />
    </svg>
    <span class="whatsapp-button__label">Chat with us</span>
  </a>
</template>

<style scoped>
.whatsapp-button {
  position: fixed;
  z-index: 1000;
  right: max(1.25rem, env(safe-area-inset-right));
  bottom: max(1.25rem, env(safe-area-inset-bottom));
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 3.75rem;
  height: 3.75rem;
  border-radius: 9999px;
  background: #25d366;
  color: #fff;
  box-shadow: 0 4px 14px rgb(0 0 0 / 22%);
  transition: transform 160ms ease, box-shadow 160ms ease;
}

.whatsapp-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 7px 18px rgb(0 0 0 / 26%);
}

.whatsapp-button:focus-visible {
  outline: 3px solid #111827;
  outline-offset: 3px;
}

.whatsapp-button svg {
  width: 2rem;
  height: 2rem;
}

.whatsapp-button__label {
  position: absolute;
  right: calc(100% + 0.75rem);
  padding: 0.5rem 0.75rem;
  border-radius: 0.375rem;
  background: #111827;
  color: #fff;
  font-size: 0.875rem;
  white-space: nowrap;
  opacity: 0;
  pointer-events: none;
  transform: translateX(0.25rem);
  transition: opacity 160ms ease, transform 160ms ease;
}

.whatsapp-button:hover .whatsapp-button__label,
.whatsapp-button:focus-visible .whatsapp-button__label {
  opacity: 1;
  transform: translateX(0);
}

@media (prefers-reduced-motion: reduce) {
  .whatsapp-button,
  .whatsapp-button__label {
    transition: none;
  }
}
</style>
