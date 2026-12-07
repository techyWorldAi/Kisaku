<template>
  <main class="auth-page login-page signup-page">
    <div class="auth-layout">
      <aside class="auth-brand-panel">
        <div class="auth-brand-message">
          <h1>Shop smart.<br />Live <span>better</span></h1>
          <p>Create an account for faster checkout, easy order tracking and reliable support.</p>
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
          <h2 class="auth-form-heading">Create your account</h2>
          <p class="auth-form-subtitle">Create an account to get started</p>

          <div v-if="success" class="auth-message auth-message-success" role="status">
            {{ success }}
          </div>
          <div v-if="error" class="auth-message auth-message-error" role="alert">
            {{ error }}
          </div>

          <form class="auth-form" @submit.prevent="handleSignup">
            <div class="auth-field">
              <label for="name">Full name</label>
              <input
                id="name"
                v-model="form.name"
                type="text"
                required
                placeholder="John Doe"
                :disabled="loading"
              />
            </div>

            <div class="auth-field">
              <label for="email">Email address</label>
              <input
                id="email"
                v-model="form.email"
                type="email"
                required
                placeholder="you@example.com"
                :disabled="loading"
              />
            </div>

            <div class="auth-field">
              <label for="password">Password</label>
              <input
                id="password"
                v-model="form.password"
                type="password"
                required
                placeholder="At least 6 characters"
                :disabled="loading"
              />
            </div>

            <div class="auth-field">
              <label for="confirm">Confirm password</label>
              <input
                id="confirm"
                v-model="form.confirmPassword"
                type="password"
                required
                placeholder="Enter your password again"
                :disabled="loading"
              />
            </div>

            <button type="submit" class="auth-submit" :disabled="loading">
              {{ loading ? 'Creating account...' : 'Create account' }}
            </button>
          </form>

          <div class="auth-provider-divider"><span>or sign up with</span></div>
          <div ref="googleButton" class="auth-google-button-container" aria-label="Sign up with Google"></div>
          <p v-if="googleMessage" class="auth-provider-message" role="status">{{ googleMessage }}</p>

          <p class="auth-form-footer">
            Already have an account?
            <router-link to="/login">Sign in</router-link>
          </p>
        </div>
      </section>
    </div>
  </main>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '../../store/auth';
import type { SignupRequest } from '../../services/api';
import { loadGoogleIdentityServices } from '../../services/googleAuth';

const form = ref({
  name: '',
  email: '',
  password: '',
  confirmPassword: '',
});

const loading = ref(false);
const error = ref('');
const success = ref('');
const googleMessage = ref('');
const googleButton = ref<HTMLElement | null>(null);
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
    text: 'signup_with',
    shape: 'rectangular',
    width,
  });
}

function handleGoogleResize() {
  window.cancelAnimationFrame(googleResizeFrame);
  googleResizeFrame = window.requestAnimationFrame(renderGoogleButton);
}

const authStore = useAuthStore();
const router = useRouter();

onMounted(async () => {
  const clientId = import.meta.env.VITE_GOOGLE_CLIENT_ID as string | undefined;
  if (!clientId) {
    googleMessage.value = 'Google sign-up is not configured.';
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
    googleMessage.value = err instanceof Error ? err.message : 'Google sign-up could not be loaded.';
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
  success.value = '';
  googleMessage.value = '';

  try {
    await authStore.googleLogin({ credential: response.credential });
    success.value = 'Signed in with Google. Redirecting...';
    setTimeout(() => {
      if (authStore.canAccessAdmin) {
        router.push('/admin/dashboard');
      } else {
        router.push('/profile');
      }
    }, 800);
  } catch (err: any) {
    googleMessage.value = err.response?.data?.error
      || err.message
      || 'Google sign-up failed. Please try again.';
  } finally {
    loading.value = false;
  }
}

async function handleSignup() {
  if (loading.value) return;

  // Reset messages
  error.value = '';
  success.value = '';

  // Validation
  if (form.value.password !== form.value.confirmPassword) {
    error.value = 'Passwords do not match.';
    return;
  }

  if (form.value.password.length < 6) {
    error.value = 'Password must be at least 6 characters.';
    return;
  }

  if (!form.value.name || !form.value.email || !form.value.password) {
    error.value = 'Please fill in all fields.';
    return;
  }

  loading.value = true;

  try {
    const userData: SignupRequest = {
      name: form.value.name,
      email: form.value.email,
      password: form.value.password,
    };

    // Call the auth store to register the user
    await authStore.signup(userData);

    success.value = 'Account created successfully. Redirecting...';

    // Wait a moment to show success message, then redirect
    setTimeout(() => {
      if (authStore.canAccessAdmin) {
        router.push('/admin/dashboard');
      } else {
        router.push('/profile');
      }
    }, 1500);

  } catch (err: any) {
    // User-friendly error messages
    if (err.code === 'NETWORK_ERROR' || err.message.includes('Network Error')) {
      error.value = 'Network error: Cannot connect to the server. Please try again.';
    } else if (err.code === 'ECONNABORTED') {
      error.value = 'Request timed out. Please try again.';
    } else if (err.response?.status === 400) {
      error.value = err.response?.data?.error || 'Invalid sign-up details. Please check your information.';
    } else if (err.response?.status === 409) {
      error.value = 'An account with this email already exists.';
    } else if (err.response?.status === 0) {
      error.value = 'Cannot connect to the server. Please try again.';
    } else {
      error.value = err.response?.data?.error || 'Sign-up failed. Please try again.';
    }
  } finally {
    loading.value = false;
  }
}
</script>

<style scoped>
.auth-google-button-container { display: flex; justify-content: center; min-height: 44px; }
</style>