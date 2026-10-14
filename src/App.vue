<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Is that avatar generated?</h1>
    <p>Many fake accounts use AI-generated faces. Check an avatar with the detector.</p>
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Generated avatars are not always malicious.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
