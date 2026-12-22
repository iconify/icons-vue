<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="glzc8fd5e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:mail-plus-corner-fill" /></template>
<style>
.glzc8fd5e {
  fill: currentColor;
  d: path("m4.482 5.068l-.776-.776A3 3 0 0 1 5 4h14a3 3 0 0 1 1.294.292l-5.001 5.001c-.322.321-.817.707-1.293.707h-4c-.476 0-.971-.386-1.293-.707Zm-2.19.638l5.001 5.001c.712.72 1.668 1.292 2.707 1.293h4c1.039-.001 1.995-.573 2.707-1.293l5.001-5.001A3 3 0 0 1 22 7v5.347a1 1 0 0 1-1.747.665a2.996 2.996 0 0 0-4.4-.114a2.95 2.95 0 0 0-.781 1.425a1 1 0 0 1-.749.749a3.007 3.007 0 0 0-2.233 3.678a1 1 0 0 1-.968 1.25H5a3 3 0 0 1-3-3V7a3 3 0 0 1 .292-1.294M19 15v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0");
}

</style>
