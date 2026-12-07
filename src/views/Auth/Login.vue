<template>
  <main class="auth-page login-page">
    <div class="auth-layout">
      <aside class="auth-brand-panel">
        <div class="auth-brand-message">
          <h1>Keep an eye<br />on your <span>orders</span></h1>
          <p>Track your purchases, get updates and enjoy a seamless shopping experience.</p>
          <ul>
            <li>
              <span class="login-feature-icon" aria-hidden="true">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor">
                  <path d="M3 7h11v10H3zM14 10h4l3 3v4h-7zM7 20a2 2 0 1 0 0-4 2 2 0 0 0 0 4Zm11 0a2 2 0 1 0 0-4 2 2 0 0 0 0 4Z" />
                </svg>
              </span>
              Fast &amp; Secure Shopping
            </li>
            <li>
              <span class="login-feature-icon" aria-hidden="true">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor">
                  <path d="m12 3 8 3v5c0 5-3.4 8.5-8 10-4.6-1.5-8-5-8-10V6l8-3Z" />
                  <path d="m9 12 2 2 4-4" />
                </svg>
              </span>
              Easy Order Tracking
            </li>
            <li>
              <span class="login-feature-icon" aria-hidden="true">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor">
                  <path d="M4 13v-2a8 8 0 0 1 16 0v2M4 13h3v6H6a2 2 0 0 1-2-2v-4Zm16 0h-3v6h1a2 2 0 0 0 2-2v-4ZM17 20c-1 1-2.7 1-5 1" />
                </svg>
              </span>
              Reliable Support
            </li>
          </ul>
          <router-link to="/shop" class="login-explore-link">
            Explore Our Store
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" aria-hidden="true">
              <path d="M5 12h14m-6-6 6 6-6 6" />
            </svg>
          </router-link>
        </div>
      </aside>

      <section class="auth-form-panel">
        <div class="auth-form-card">
          <router-link to="/" class="auth-mobile-brand" aria-label="Kisaku Supply Agencies home">
            <img src="/Kisaku_Supply_Agencies_Logo-removebg-preview.png" alt="Kisaku" />
            <span>Shop Smart. Live Better.</span>
          </router-link>
          <h2 class="auth-form-heading">Welcome Back</h2>
          <p class="auth-form-subtitle">Sign in to your account to continue</p>

          <section v-if="demoMode" class="auth-demo-panel">
            <h2>Local demo accounts</h2>
            <p>Try shopping, administration, or staff order handling. Changes stay in this browser.</p>
            <div class="auth-demo-options" aria-label="Choose a demo account">
              <button
                v-for="account in demoAccounts"
                :key="account.role"
                type="button"
                class="capitalize"
                :aria-pressed="selectedDemoAccount.role === account.role"
                @click="selectedDemoAccount = account"
              >
                {{ account.role }}
              </button>
            </div>
            <dl class="auth-demo-credentials">
              <dt>Email</dt>
              <dd>{{ selectedDemoAccount.email }}</dd>
              <dt>Password</dt>
              <dd>{{ selectedDemoAccount.password }}</dd>
            </dl>
            <button type="button" class="auth-demo-fill" @click="fillDemoAccount(selectedDemoAccount)">
              Fill login details
            </button>
            <div>
              <button type="button" class="auth-demo-reset" @click="resetDemoStore">
                Reset demo data
              </button>
            </div>
          </section>

          <div v-if="error" class="auth-message auth-message-error" role="alert">
            {{ error }}
          </div>
          <div v-if="statusMessage" class="auth-message auth-message-success" role="status">
            {{ statusMessage }}
          </div>

          <form class="auth-form" @submit.prevent="handleLogin">
            <div class="auth-field">
              <label for="email">Email Address</label>
              <div class="login-input-wrap">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" aria-hidden="true">
                  <rect x="3" y="5" width="18" height="14" rx="2" />
                  <path d="m3 7 9 6 9-6" />
                </svg>
                <input
                  id="email"
                  v-model="email"
                  type="email"
                  required
                  placeholder="you@example.com"
                  :disabled="loading"
                />
              </div>
            </div>
            <div class="auth-field">
              <label for="password">Password</label>
              <div class="login-input-wrap">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" aria-hidden="true">
                  <rect x="4" y="10" width="16" height="11" rx="2" />
                  <path d="M8 10V7a4 4 0 0 1 8 0v3m-4 5v2" />
                </svg>
                <input
                  id="password"
                  v-model="password"
                  :type="showPassword ? 'text' : 'password'"
                  required
                  placeholder="Enter your password"
                  :disabled="loading"
                />
                <button
                  type="button"
                  class="login-password-toggle"
                  :aria-label="showPassword ? 'Hide password' : 'Show password'"
                  @click="showPassword = !showPassword"
                >
                  <svg v-if="showPassword" viewBox="0 0 24 24" fill="none" stroke="currentColor" aria-hidden="true">
                    <path d="M3 3 21 21M10.6 10.6a2 2 0 0 0 2.8 2.8M9.9 5.2A10.7 10.7 0 0 1 12 5c5 0 8.5 4.5 9 7-.2 1.1-.9 2.3-2 3.4M6.2 6.2C3.9 7.7 2.3 10 2 12c.5 2.5 4 7 10 7 1.1 0 2.1-.2 3-.5" />
                  </svg>
                  <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" aria-hidden="true">
                    <path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7S2 12 2 12Z" />
                    <circle cx="12" cy="12" r="3" />
                  </svg>
                </button>
              </div>
            </div>
            <div class="login-form-options">
              <span class="login-remember"><span aria-hidden="true">✓</span> Remember me</span>
              <router-link to="/forgot-password" class="auth-forgot-link">Forgot password?</router-link>
            </div>
            <button type="submit" class="auth-submit" :disabled="loading">
              {{ loading ? 'Signing in...' : 'Log In' }}
            </button>
          </form>

          <div class="auth-provider-divider"><span>or</span></div>
          <div ref="googleButton" class="auth-google-button-container" aria-label="Continue with Google"></div>
          <p v-if="googleMessage" class="auth-provider-message" role="status">{{ googleMessage }}</p>

          <p class="auth-form-footer">
            Don't have an account?
            <router-link to="/signup">Sign Up</router-link>
          </p>
        </div>
      </section>
    </div>
  </main>
</template>

<style scoped>
.auth-forgot-link { color: #075397; font-size: 0.82rem; font-weight: 700; text-decoration: none; }
.auth-forgot-link:hover { text-decoration: underline; }
.auth-google-button-container { display: flex; justify-content: center; min-height: 44px; }
</style>

<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { useAuthStore } from '../../store/auth';
import { isDemoMode, resetDemoData } from '../../services/demoStore';
import { loadGoogleIdentityServices } from '../../services/googleAuth';

const email = ref('');
const password = ref('');
const showPassword = ref(false);
const loading = ref(false);
const error = ref('');
const statusMessage = ref('');
const googleMessage = ref('');
const googleButton = ref<HTMLElement | null>(null);

const authStore = useAuthStore();
const router = useRouter();
const route = useRoute();
const demoMode = isDemoMode();
const demoAccounts = [
  { role: 'customer', email: 'customer@kisaku.test', password: 'KisakuDemo123!' },
  { role: 'admin', email: 'admin@kisaku.test', password: 'KisakuAdmin123!' },
  { role: 'staff', email: 'staff@kisaku.test', password: 'KisakuStaff123!' },
] as const;
const selectedDemoAccount = ref<(typeof demoAccounts)[number]>(demoAccounts[0]);
let googleResizeFrame = 0;

function renderGoogleButton() {
  const container = googleButton.value;
  if (!container || !window.google) return;
  const width = Math.min(390, Math.floor(container.clientWidth));
  if (width <= 0) return;

  container.replaceChildren();
  window.google.accounts.id.renderButton(container, {
    type: 'standard',
    theme: 'outline',
    size: 'large',
    text: 'continue_with',
    shape: 'rectangular',
    width,
  });
}

function handleGoogleResize() {
  window.cancelAnimationFrame(googleResizeFrame);
  googleResizeFrame = window.requestAnimationFrame(renderGoogleButton);
}

function fillDemoAccount(account: (typeof demoAccounts)[number]) {
  email.value = account.email;
  password.value = account.password;
  error.value = '';
}

function resetDemoStore() {
  resetDemoData();
  authStore.logout();
  error.value = '';
  statusMessage.value = 'Demo data has been reset. Your sample products and order history are restored.';
}

onMounted(async () => {
  const clientId = import.meta.env.VITE_GOOGLE_CLIENT_ID as string | undefined;
  if (!clientId) {
    googleMessage.value = 'Google sign-in is not configured.';
    return;
  }

  try {
    await loadGoogleIdentityServices();
    if (!googleButton.value || !window.google) return;
    window.google.accounts.id.initialize({
      client_id: clientId,
      callback: handleGoogleCredential,
    });
    renderGoogleButton();
    window.addEventListener('resize', handleGoogleResize);
  } catch (err: unknown) {
    googleMessage.value = err instanceof Error ? err.message : 'Google sign-in could not be loaded.';
  }
});

onUnmounted(() => {
  window.removeEventListener('resize', handleGoogleResize);
  window.cancelAnimationFrame(googleResizeFrame);
});

async function handleGoogleCredential(response: { credential: string }) {
  if (loading.value) return;
  loading.value = true;
  error.value = '';
  googleMessage.value = '';

  try {
    const authResponse = await authStore.googleLogin({ credential: response.credential });
    const redirect = route.query.redirect;
    const safeRedirect = typeof redirect === 'string'
      && redirect.startsWith('/')
      && !redirect.startsWith('//')
      && !['/login', '/signup'].includes(redirect)
      ? redirect
      : null;
    const defaultDestination = authResponse.user.role === 'vendor'
      ? '/vendor'
      : authResponse.user.role === 'sales_agent'
        ? '/admin/sales'
        : authResponse.user.role === 'admin'
          || authResponse.user.role === 'staff'
          || authResponse.user.role === 'vendor_support'
          || authResponse.user.role === 'logistics'
          ? '/admin/dashboard'
          : '/';
    await router.push(safeRedirect ?? defaultDestination);
  } catch (err: any) {
    googleMessage.value = err.response?.data?.error
      || err.message
      || 'Google sign-in failed. Please try again.';
  } finally {
    loading.value = false;
  }
}

async function handleLogin() {
  if (loading.value) return;

  loading.value = true;
  error.value = '';

  try {
    const authResponse = await authStore.login({
      email: email.value,
      password: password.value,
    });
    const redirect = route.query.redirect;
    const safeRedirect = typeof redirect === 'string'
      && redirect.startsWith('/')
      && !redirect.startsWith('//')
      && !['/login', '/signup'].includes(redirect)
      ? redirect
      : null;
    const defaultDestination = authResponse.user.role === 'vendor'
      ? '/vendor'
      : authResponse.user.role === 'sales_agent'
        ? '/admin/sales'
        : authResponse.user.role === 'admin'
          || authResponse.user.role === 'staff'
          || authResponse.user.role === 'vendor_support'
          || authResponse.user.role === 'logistics'
          ? '/admin/dashboard'
          : '/';
    await router.push(safeRedirect ?? defaultDestination);
  } catch (err: any) {
    if (err.response?.data?.error) {
      error.value = err.response.data.error;
    } else if (err.message) {
      error.value = err.message;
    } else {
      error.value = 'Login failed. Please try again.';
    }
  } finally {
    loading.value = false;
  }
}
</script>