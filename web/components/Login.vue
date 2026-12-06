<script setup lang="ts">
import { computed, ref } from "vue";

import { validPassword, validUsername } from "../../src/account-input.ts";

const props = defineProps<{ busy: boolean; savingVisit: boolean }>();
const emit = defineEmits<{
  submit: [credentials: { username: string; password: string }, creating: boolean];
  clearError: [];
}>();

const creating = ref(false);
const username = ref("");
const password = ref("");

const cleanUsername = computed(() => username.value.trim());
const usernameTouched = computed(() => username.value.length > 0);
const usernameValid = computed(() => validUsername(cleanUsername.value));
const usernameRules = computed(() => [
  { text: `3–32 characters`, valid: cleanUsername.value.length >= 3 && cleanUsername.value.length <= 32 },
  { text: "Letters, digits, underscores, or hyphens only", valid: /^[A-Za-z0-9_-]+$/.test(cleanUsername.value) },
]);
const passwordValid = computed(() => validPassword(password.value));
const passwordTouched = computed(() => password.value.length > 0);
const passwordRules = computed(() => [
  { text: `10–128 characters`, valid: passwordValid.value },
  // Every character type is permitted by the backend. This is satisfied by any nonempty password.
  { text: "Letters, numbers, spaces, and symbols allowed", valid: passwordTouched.value },
]);

function submit() {
  if (props.busy || (creating.value && (!passwordValid.value || !usernameValid.value))) return;
  emit("submit", { username: username.value.trim(), password: password.value }, creating.value);
}

function switchMode() {
  creating.value = !creating.value;
  password.value = "";
  emit("clearError");
}
</script>

<template>
  <form class="home-card login-form" @submit.prevent="submit">
    <h2 id="login-form-heading" class="home-strip">
      <span :key="creating ? 'create' : 'signin'" class="login-mode-title">
        {{ creating ? "Create account" : "Sign in" }}
      </span>
    </h2>

    <fieldset class="home-box" :disabled="busy" aria-labelledby="login-form-heading">
      <p v-if="savingVisit">
        Sign in or create an account to save this room to your history.
      </p>

      <label>
        Username
        <span class="password-field" :class="{ 'password-valid': creating && usernameTouched && usernameValid, 'password-invalid': creating && usernameTouched && !usernameValid }">
          <input v-model="username" aria-label="Username" autocomplete="username" autocapitalize="off" required
            :aria-invalid="creating && usernameTouched && !usernameValid ? 'true' : undefined"
            :aria-describedby="creating ? 'username-requirements' : undefined" />
          <span v-if="creating && usernameTouched" class="password-indicator" aria-hidden="true">{{ usernameValid ? '✓' : '✕' }}</span>
        </span>
      </label>
      <ul v-if="creating" id="username-requirements" class="account-requirements" aria-live="polite" aria-atomic="true">
        <li v-for="(rule, index) in usernameRules" :key="index" :class="{ met: usernameTouched && rule.valid, unmet: usernameTouched && !rule.valid }">
          <span class="requirement-icon" aria-hidden="true">{{ usernameTouched ? (rule.valid ? '✓' : '✕') : '○' }}</span>
          <span>{{ rule.text }}<span class="requirement-sr">{{ usernameTouched ? (rule.valid ? ': satisfied' : ': not satisfied') : '' }}</span></span>
        </li>
      </ul>

      <label>
        Password
        <span class="password-field" :class="{ 'password-valid': creating && passwordTouched && passwordValid, 'password-invalid': creating && passwordTouched && !passwordValid }">
          <input v-model="password" type="password" aria-label="Password"
            :autocomplete="creating ? 'new-password' : 'current-password'" required
            :aria-invalid="creating && passwordTouched && !passwordValid ? 'true' : undefined"
            :aria-describedby="creating ? 'password-requirements' : undefined" />
          <span v-if="creating && passwordTouched" class="password-indicator" aria-hidden="true">{{ passwordValid ? '✓' : '✕' }}</span>
        </span>
      </label>

      <ul v-if="creating" id="password-requirements" class="account-requirements" aria-live="polite" aria-atomic="true">
        <li v-for="(rule, index) in passwordRules" :key="index" :class="{ met: passwordTouched && rule.valid, unmet: passwordTouched && !rule.valid }">
          <span class="requirement-icon" aria-hidden="true">{{ passwordTouched ? (rule.valid ? '✓' : '✕') : '○' }}</span>
          <span>{{ rule.text }}<span class="requirement-sr">{{ passwordTouched ? (rule.valid ? ': satisfied' : ': not satisfied') : '' }}</span></span>
        </li>
      </ul>

      <button type="submit" :disabled="creating && (!passwordValid || !usernameValid)">{{ creating ? "Create account" : "Sign in" }}</button>
      <button type="button" @click="switchMode">
        {{ creating ? "Use an existing account" : "Create an account" }}
      </button>
      <slot />
    </fieldset>
  </form>
</template>

<style scoped>
.login-form {
  width: 100%;
  margin: 0.9rem 0 0;
}

.login-form fieldset {
  display: grid;
  gap: 0.75rem;
  margin: 0;
}

.login-form p {
  margin: 0;
}

.login-form label {
  display: grid;
  gap: 0.25rem;
}
.password-field { position: relative; display: block; }
.password-field input { width: 100%; padding-inline-end: 2.2rem; }
.password-field.password-valid input { border-color: #21864b; }
.password-field.password-invalid input { border-color: #ff8c9c; }
.password-indicator { position: absolute; inset-inline-end: 0.7rem; top: 50%; transform: translateY(-50%); pointer-events: none; font-weight: 800; }
.password-valid .password-indicator, .account-requirements .met .requirement-icon { color: #21864b; }
.password-invalid .password-indicator, .account-requirements .unmet .requirement-icon { color: #ff8c9c; }
.account-requirements { list-style: none; margin: -0.35rem 0 0; padding: 0; font-size: 0.8rem; line-height: 1.5; display: grid; gap: 0.15rem; }
.account-requirements li { display: grid; grid-template-columns: 1.25rem minmax(0, 1fr); gap: 0.25rem; align-items: start; }
.requirement-icon { display: block; width: 1.25rem; text-align: center; font-weight: 800; }
.requirement-sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); }
.login-mode-title {
  display: inline-block;
  animation: login-mode-in 160ms ease-out;
}

@keyframes login-mode-in {
  from { opacity: 0; transform: translateY(3px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  .login-mode-title { animation: none; }
}
</style>
