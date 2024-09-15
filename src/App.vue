<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Put names to faces</h1>
    <p>Help for working out who is in an unlabelled family photo.</p>
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Ask relatives; they usually know.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
